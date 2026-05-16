# WiFi QR Code Template

Let guests connect to your WiFi by scanning a QR code — no typing the password.

## Format

```
WIFI:T:WPA;S:YourNetworkName;P:YourPassword;H:false;;
```

## Fields

| Field | Value | Notes |
|-------|-------|-------|
| `T` | Security type | `WPA` (most common), `WEP` (older), `nopass` (open network) |
| `S` | Network name (SSID) | Your WiFi name exactly as it appears |
| `P` | Password | Your WiFi password |
| `H` | Hidden network | `true` if SSID is hidden, `false` otherwise |

## Examples

### WPA2 (most common home/office WiFi)

```
WIFI:T:WPA;S:MyHomeNetwork;P:MyPassword123;H:false;;
```

### WPA2 with special characters in password

*If your SSID or password contains `;`, `,`, `"`, or `\` — escape them with a backslash `\`:*

```
WIFI:T:WPA;S:My\;Network;P:Pass\;word;H:false;;
```

### Open network (no password)

```
WIFI:T:nopass;S:GuestWiFi;H:false;;
```

### Hidden network (SSID not broadcast)

```
WIFI:T:WPA;S:HiddenNet;P:SecretPass;H:true;;
```

### WEP (older routers)

```
WIFI:T:WEP;S:OldRouter;P:abc123;H:false;;
```

## Common Print Use Cases

| Use Case | Where to Display |
|----------|-----------------|
| Café / restaurant | Table cards, menu bottom |
| Hotel room | Key card insert, bedside card |
| Office reception | Visitor desk, sign-in sheet |
| Airbnb / rental | Welcome booklet, wall print |
| Conference room | Whiteboard, wall label |

## Security Note

WiFi QR codes embed your password in the QR data. Anyone who scans the QR code gets your password. For guest networks:
- Use a **separate guest network** with a different password
- Change the guest password periodically and reprint the QR code

---

> Generate your WiFi QR code — paste the formatted string above into the [QR Code Generator](https://ultimatetools.io/tools/qr-tools/qr-code-generator/). Free, no account, PNG download.
