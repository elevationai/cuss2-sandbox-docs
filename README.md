# CUSS2 Sandbox Documentation

Official documentation for the CUSS2 Sandbox - a complete testing environment for IATA Common Use Self Service (CUSS) 2.0 applications.

---

## Documentation Structure

```
cuss2-sandbox-docs/
├── README.md           # This file - documentation overview
├── api/                # API documentation for developers
│   └── README.md       # REST API reference, curl examples, testing flows
└── ui/                 # UI documentation for end users
    ├── ONBOARDING.md   # Quick start guide (mirrors in-app onboarding)
    └── USER-GUIDE.md   # Comprehensive user guide
```

---

## Quick Links

### For Developers (API Integration)

| Document | Description |
|----------|-------------|
| [API Reference](api/README.md) | REST endpoints, authentication, scanner simulation, event emulation |

**Key topics covered:**
- OAuth authentication flow
- REST endpoint reference with curl examples
- Scanner read simulation (barcode, MRZ, ePassport)
- Platform event emulation
- Swagger UI reference

### For End Users (Sandbox UI)

| Document | Description |
|----------|-------------|
| [Onboarding Guide](ui/ONBOARDING.md) | Quick start - get running in 5 minutes |
| [User Guide](ui/USER-GUIDE.md) | Comprehensive guide to all Sandbox features |

**Key topics covered:**
- Creating and managing applications
- Configuring hardware contexts
- Launching and testing applications
- Device simulation (scanners, printers, scales, belts)
- Visibility and sharing settings
- TypeScript and Angular integration

---

## What is CUSS2?

**CUSS (Common Use Self Service)** is an IATA standard for airport self-service kiosks. CUSS 2.0 is the modern, web-based evolution of this standard, enabling airlines and airports to deploy common-use kiosk applications.

### The CUSS2 Sandbox

The CUSS2 Sandbox provides:

- **Complete Testing Environment** - No physical hardware required
- **14 Device Types** - All standard CUSS2 peripherals simulated
- **Real-time Event Feed** - Monitor application-platform communication
- **Multi-organization Support** - Team collaboration with visibility controls
- **TypeScript/Angular Libraries** - First-class developer experience

---

## Getting Started

### New to CUSS2 Sandbox?

1. **Start here:** [Onboarding Guide](ui/ONBOARDING.md) - Create your first application in 5 minutes
2. **Deep dive:** [User Guide](ui/USER-GUIDE.md) - Learn all features and capabilities
3. **API testing:** [API Reference](api/README.md) - Automate testing with curl/scripts

### Integration Path

```
1. Create Application (UI)     →  Get CLIENT-ID & CLIENT-SECRET
2. Configure Context (UI)      →  Select devices for your app
3. Test via UI                 →  Launch app, simulate device interactions
4. Automate via API            →  Script scanner reads, platform events
5. Build your CUSS2 App        →  Use TypeScript or Angular libraries
```

---

## Supported Device Types

| Category | Devices |
|----------|---------|
| **Communication** | Announce (speakers), Headset |
| **Printing** | ATB (Boarding Pass), BTP (Bag Tag) |
| **Input** | KeyPad, Scanner, RFID, Document Reader, Payment |
| **Baggage** | Insertion Belt, Parking Belt, Verification Belt, Scale |
| **Application** | CUSS 2.0 App Launcher (CLA) |

---

## External Resources

| Resource | Link |
|----------|------|
| **Sandbox UI** | https://sandbox.cuss2.dev |
| **API (Swagger)** | https://cloudsandbox.azurewebsites.net/docs |
| **CUSS2 TypeScript Library** | `npm install @cuss/cuss2-ts` |
| **CUSS2 Angular Library** | `npm install @elevation/cuss2-angular` |
| **E2E Test Examples** | [cuss2-e2e](https://github.com/elevationai/cuss2-e2e) |
| **IATA CUSS Standard** | [IATA Common Use](https://www.iata.org/en/programs/passenger/common-use/) |

---

## Support

- **Issues:** [GitHub Issues](https://github.com/elevationai/CUSS2-Sandbox/issues)
- **Documentation Issues:** [Docs Issues](https://github.com/elevationai/cuss2-sandbox-docs/issues)

---

*The CUSS2 Sandbox implements the IATA Common Use Self Service 2.0 standard for airport kiosk applications.*
