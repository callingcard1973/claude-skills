---
name: aliyun-dns
description: Add Alibaba Cloud (Aliyun) DirectMail DNS records to A2 Hosting cPanel for domain email verification. Use when configuring Aliyun mail sending for any domain on A2 Hosting.
---

# Aliyun DirectMail DNS Configuration via cPanel

## When to Use

- User provides Aliyun DirectMail domain configuration (ownership, SPF, DKIM, DMARC, MX)
- Need to add/update DNS TXT records on A2 Hosting cPanel for email authentication
- User says "add aliyun dns", "configure aliyun mail", or pastes Aliyun domain config

## Prerequisites

- **cPanel host**: nl1-cl8-ats1.a2hosting.com:2083
- **cPanel user**: loaiidil
- **API token**: 3KN7DT1EROZH79X3UWI3LUV4MJF5KXHX
- **API method**: cPanel API2 (json-api), module ZoneEdit

## Records to Add (from Aliyun config)

For each domain, Aliyun requires these DNS records:

| # | Type | Host Record | Purpose |
|---|------|-------------|---------|
| 1 | TXT | `aliyundm.{domain}` | Ownership verification |
| 2 | TXT | `{domain}` | SPF (`include:spfdm-ap-southeast-1.aliyun.com`) |
| 3 | TXT | `aliyun-ap-southeast-1._domainkey.{domain}` | DKIM |
| 4 | TXT | `_dmarc.{domain}` | DMARC |
| 5 | MX | `{domain}` | `mxdm-ap-southeast-1.aliyun.com` |

## Step-by-step

### 1. Parse domain and record values from user input

Extract from the Aliyun config page:
- Domain name
- Ownership code (record 1)
- DKIM public key (record 3)
- Check if MX is already verified

### 2. Check existing records

```bash
curl -s -H "Authorization: cpanel loaiidil:3KN7DT1EROZH79X3UWI3LUV4MJF5KXHX" \
  "https://nl1-cl8-ats1.a2hosting.com:2083/execute/DNS/parse_zone?zone={domain}" | python3 -c "
import json,sys,base64
d=json.load(sys.stdin)
for r in d.get('data',[]):
    if r.get('record_type') in ('TXT','MX'):
        name = r.get('dname_raw','')
        data = [base64.b64decode(x).decode() for x in r.get('data_b64',[])]
        val = ' '.join(data)
        print(f\"line={r['line_index']:3} {r['record_type']:5} {name:50} {val[:100]}\")"
```

### 3. Add new records (use cPanel API2)

**Add a new TXT record:**
```bash
curl -s -G -H "Authorization: cpanel loaiidil:3KN7DT1EROZH79X3UWI3LUV4MJF5KXHX" \
  "https://nl1-cl8-ats1.a2hosting.com:2083/json-api/cpanel" \
  --data-urlencode "cpanel_jsonapi_apiversion=2" \
  --data-urlencode "cpanel_jsonapi_module=ZoneEdit" \
  --data-urlencode "cpanel_jsonapi_func=add_zone_record" \
  --data-urlencode "domain={domain}" \
  --data-urlencode "name={host}.{domain}." \
  --data-urlencode "type=TXT" \
  --data-urlencode "txtdata={value}" \
  --data-urlencode "ttl=14400"
```

**Delete a record (by line index):**
```bash
curl -s -G -H "Authorization: cpanel loaiidil:3KN7DT1EROZH79X3UWI3LUV4MJF5KXHX" \
  "https://nl1-cl8-ats1.a2hosting.com:2083/json-api/cpanel" \
  --data-urlencode "cpanel_jsonapi_apiversion=2" \
  --data-urlencode "cpanel_jsonapi_module=ZoneEdit" \
  --data-urlencode "cpanel_jsonapi_func=remove_zone_record" \
  --data-urlencode "domain={domain}" \
  --data-urlencode "line={line_index}"
```

**CRITICAL**: `edit_zone_record` does NOT edit in-place — it ADDS a duplicate. Always use DELETE + ADD pattern. Re-query line indices between each deletion (they shift).

### 4. SPF handling

- If SPF record **exists**: UPDATE it to add `include:spfdm-ap-southeast-1.aliyun.com` before `-all`
- If SPF record **doesn't exist**: ADD new: `v=spf1 include:spfdm-ap-southeast-1.aliyun.com -all`
- Keep existing includes (spf.brevo.com, _spf.google.com, etc.)

### 5. DMARC handling

- If DMARC record **exists**: UPDATE to Aliyun's value OR keep existing if stricter
- If DMARC record **doesn't exist**: ADD new with Aliyun's value

### 6. Verify with success check

Response `status: 1` = success. Check `newserial` increments.

## Important Notes

- Use `--data-urlencode` for DKIM values (contain +, /, = characters)
- UAPI `DNS/add_zone_record` does NOT work on this server - use API2 `ZoneEdit`
- Domain names in `name` field must end with `.` (e.g., `aliyundm.cifn.eu.`)
- Always check existing records first to avoid duplicates
- SPF: merge includes, don't create duplicate SPF records
