# vCard QR Code Template

Encode your contact details into a QR code. When scanned, the phone offers to add you to the contacts app automatically.

## vCard 3.0 Format

```
BEGIN:VCARD
VERSION:3.0
FN:First Last
N:Last;First;;;
ORG:Company Name
TITLE:Job Title
TEL;TYPE=CELL:+1234567890
TEL;TYPE=WORK:+1234567890
EMAIL:you@email.com
URL:https://yourwebsite.com
ADR;TYPE=WORK:;;Street Address;City;State;ZIP;Country
NOTE:Any additional notes
END:VCARD
```

## Field Reference

| Field | Format | Required |
|-------|--------|----------|
| `FN` | Full name (display name) | Yes |
| `N` | Last;First;Middle;Prefix;Suffix | Yes |
| `ORG` | Company or organization | No |
| `TITLE` | Job title / role | No |
| `TEL;TYPE=CELL` | Mobile number with country code | No |
| `TEL;TYPE=WORK` | Work phone with country code | No |
| `TEL;TYPE=HOME` | Home phone | No |
| `EMAIL` | Email address | No |
| `URL` | Website URL | No |
| `ADR;TYPE=WORK` | ;;Street;City;State;ZIP;Country | No |
| `NOTE` | Free text notes | No |

## Filled Example (Freelancer)

```
BEGIN:VCARD
VERSION:3.0
FN:Priya Sharma
N:Sharma;Priya;;;
ORG:Priya Sharma Design
TITLE:UI/UX Designer
TEL;TYPE=CELL:+919876543210
EMAIL:priya@priyaworks.com
URL:https://priyaworks.com
NOTE:Available for freelance projects
END:VCARD
```

## Filled Example (Corporate)

```
BEGIN:VCARD
VERSION:3.0
FN:James Carter
N:Carter;James;;;
ORG:Acme Corp
TITLE:Sales Manager
TEL;TYPE=CELL:+14155552671
TEL;TYPE=WORK:+14155551234
EMAIL:james.carter@acme.com
URL:https://acme.com
ADR;TYPE=WORK:;;123 Market St;San Francisco;CA;94105;USA
END:VCARD
```

## Tips

- **Always include country code** in phone numbers (`+91`, `+1`, `+44`) for international compatibility
- **Keep it short** — more fields = more complex QR = harder to scan
- **Test before printing** — scan on Android and iOS to confirm contact saves correctly
- Omit fields you don't want to share — fewer fields = smaller QR code

## Use Cases

| Use Case | Recommended Fields |
|----------|--------------------|
| Business card | FN, ORG, TITLE, TEL, EMAIL, URL |
| Conference badge | FN, ORG, TITLE, EMAIL |
| Email signature | FN, TEL, EMAIL, URL |
| Marketing material | FN, ORG, URL |

---

> Generate your vCard QR code — paste the formatted block above into the [QR Code Generator](https://ultimatetools.io/tools/qr-tools/qr-code-generator/). Free, no account, PNG download.
