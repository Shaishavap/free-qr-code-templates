# Email QR Code Template

Encode an email address (with optional pre-filled subject and body) into a QR code. When scanned, opens the phone's email app with the fields pre-filled.

## Format

```
mailto:email@example.com?subject=Subject Line&body=Pre-filled body text here
```

## Examples

### Email address only

```
mailto:contact@yourcompany.com
```

### With subject line

```
mailto:support@yourcompany.com?subject=Support Request
```

### With subject and body

```
mailto:sales@yourcompany.com?subject=Product Enquiry&body=Hello, I would like to know more about your products.
```

### Multiple recipients

```
mailto:primary@example.com,cc@example.com?subject=Hello
```

## URL Encoding

If your subject or body contains special characters, encode them:

| Character | Encoded |
|-----------|---------|
| Space | `%20` |
| & | `%26` |
| = | `%3D` |
| # | `%23` |
| Line break | `%0A` |

### Example with encoded characters

```
mailto:hello@example.com?subject=Meeting%20Request&body=Hi%2C%0A%0AI%20would%20like%20to%20schedule%20a%20call.
```

## Use Cases

| Use Case | Template |
|----------|----------|
| Contact / enquiry button | `mailto:info@yoursite.com?subject=Enquiry` |
| Support ticket | `mailto:support@yoursite.com?subject=Support%20Ticket` |
| Job applications | `mailto:jobs@company.com?subject=Application%20-%20Role%20Name` |
| Feedback form | `mailto:feedback@yoursite.com?subject=Feedback` |
| Event RSVP | `mailto:events@yoursite.com?subject=RSVP%20-%20Event%20Name` |

## Notes

- Body text is a suggestion only — the user can edit before sending
- Keep body text short — long bodies create complex QR codes
- Test on both iOS and Android before printing — app behaviour varies

---

> Generate your email QR code — paste the mailto: string into the [QR Code Generator](https://ultimatetools.io/tools/qr-tools/qr-code-generator/). Free, no account.
