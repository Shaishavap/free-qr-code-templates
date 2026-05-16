# SMS QR Code Template

Encode a phone number (with optional pre-filled message) into a QR code. When scanned, opens the phone's messaging app with the number and message pre-filled.

## Format

### iOS / Android (universal)

```
smsto:+1234567890:Your pre-filled message here
```

### Standard format (most scanners)

```
sms:+1234567890?body=Your pre-filled message here
```

### Number only (no message)

```
sms:+1234567890
```

## Examples

### Customer support

```
smsto:+14155551234:Hi, I need help with my order.
```

### Appointment booking

```
smsto:+14155551234:I'd like to book an appointment.
```

### WhatsApp (uses wa.me link instead of sms:)

```
https://wa.me/14155551234?text=Hello%2C%20I%20have%20a%20question.
```

*WhatsApp links use URL format — use the URL QR template with this link.*

## Compatibility Notes

| Format | iOS | Android | Notes |
|--------|-----|---------|-------|
| `smsto:number:message` | ✓ | ✓ | Most compatible |
| `sms:number?body=message` | ✓ | ✓ | Also widely supported |
| `sms:number` | ✓ | ✓ | Number only, always works |

## Use Cases

| Use Case | Template |
|----------|----------|
| Business text line | `smsto:+1XXXXXXXXXX:Hi, I'd like more information.` |
| Review request | `smsto:+1XXXXXXXXXX:I'd like to leave a review.` |
| Delivery / appointment | `smsto:+1XXXXXXXXXX:Confirming my appointment for [date].` |
| Contest / campaign | `smsto:+1XXXXXXXXXX:ENTER` |

## Tips

- Always include the country code (`+1`, `+44`, `+91`) for international compatibility
- Keep the pre-filled message short — longer messages create more complex QR codes
- Test on both iOS and Android before printing

---

> Generate your SMS QR code — paste the `smsto:` or `sms:` string into the [QR Code Generator](https://ultimatetools.io/tools/qr-tools/qr-code-generator/). Free, no account, PNG download.
