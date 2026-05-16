# Bulk QR Code CSV Template

Generate hundreds of QR codes at once by uploading a CSV file to the [Bulk QR Code Generator](https://ultimatetools.io/tools/qr-tools/bulk-qr-code-generator/).

## CSV Format

```csv
label,data
```

- **label** — the filename for the downloaded QR code image (e.g. `product-001` → `product-001.png`)
- **data** — the content to encode (URL, text, WiFi string, vCard, etc.)

## Example CSV Files

### Product URLs

```csv
label,data
product-red-widget,https://yourstore.com/products/red-widget
product-blue-widget,https://yourstore.com/products/blue-widget
product-green-widget,https://yourstore.com/products/green-widget
```

### Event Badges (vCard)

```csv
label,data
badge-alice-smith,"BEGIN:VCARD
VERSION:3.0
FN:Alice Smith
ORG:Acme Corp
TITLE:CTO
TEL;TYPE=CELL:+14155551001
EMAIL:alice@acme.com
END:VCARD"
badge-bob-jones,"BEGIN:VCARD
VERSION:3.0
FN:Bob Jones
ORG:Beta Inc
TITLE:Founder
TEL;TYPE=CELL:+14155551002
EMAIL:bob@beta.com
END:VCARD"
```

### WiFi for Multiple Rooms / Offices

```csv
label,data
wifi-lobby,"WIFI:T:WPA;S:LobbyGuest;P:lobby2026;H:false;;"
wifi-meeting-room-a,"WIFI:T:WPA;S:MeetingRoomA;P:meetA2026;H:false;;"
wifi-meeting-room-b,"WIFI:T:WPA;S:MeetingRoomB;P:meetB2026;H:false;;"
wifi-executive-lounge,"WIFI:T:WPA;S:ExecutiveNet;P:exec2026;H:true;;"
```

### Inventory / Asset Tags

```csv
label,data
asset-laptop-001,https://inventory.yourcompany.com/assets/laptop-001
asset-laptop-002,https://inventory.yourcompany.com/assets/laptop-002
asset-monitor-001,https://inventory.yourcompany.com/assets/monitor-001
asset-chair-001,https://inventory.yourcompany.com/assets/chair-001
```

### Membership Cards

```csv
label,data
member-001,https://yourclub.com/member/001
member-002,https://yourclub.com/member/002
member-003,https://yourclub.com/member/003
```

## Tips

- **Label** — use lowercase, hyphens only, no spaces. This becomes the filename.
- **Data with commas** — wrap in double quotes: `"data,with,commas"`
- **Data with quotes** — escape with double-quote: `"data with ""quoted"" text"`
- **vCard data** — use quotes around the whole block and newlines inside
- **Max rows** — depends on the tool; for very large batches (1000+), split into multiple files
- **Test one row first** — generate a single QR code manually before running the full batch

## Blank Template

Copy this and fill in your data:

```csv
label,data
row-001,
row-002,
row-003,
row-004,
row-005,
```

---

> Upload your CSV to the [Bulk QR Code Generator](https://ultimatetools.io/tools/qr-tools/bulk-qr-code-generator/) — generates all QR codes at once and downloads them as a ZIP file. Free, no account, no upload to a server.
