# CUSS2 Sandbox Onboarding Guide

Welcome to the CUSS2 Sandbox! Your complete testing environment for Common Use Self Service (CUSS) 2.0 applications.

---

## Quick Start - Get Running in 5 Minutes

Create your first CUSS2 application and start testing immediately.

### Create Your Application

To create a new application, you'll need to provide:

| Field | Description |
|-------|-------------|
| **Application Name** | A descriptive name for your CUSS2 app (e.g., "My CUSS2 App") |
| **Company Code** | Your organization identifier (e.g., "MYCOMPANY") |
| **Client ID** | A unique identifier for OAuth authentication (e.g., "my-client-id") |
| **Application URL** | The URL where your application is hosted (e.g., "https://myapp.example.com") |

---

## Test Application Parameters

Once you have an application, you'll receive connection parameters:

| Parameter | Description |
|-----------|-------------|
| `CLIENT-ID` | Your application's unique client identifier |
| `CLIENT-SECRET` | Your application's secret key (auto-generated) |
| `CUSS-WSS` | WebSocket endpoint: `https://api.sandbox.cuss2.dev/platform/subscribe` |
| `OAUTH-URL` | OAuth token endpoint: `https://api.sandbox.cuss2.dev/oauth/token` |

---

## 6-Step Integration Process

### Step 1: Installation

```bash
npm install @cuss/cuss2-ts
```

### Step 2: Import the Library

```javascript
import { Cuss2 } from "@cuss/cuss2-ts";
```

### Step 3: Authentication

Connect with your client credentials:

```javascript
const params = new URLSearchParams(window.location.search);
const clientId = params.get('client-id');
const clientSecret = params.get('client-secret');
const cuss2 = await Cuss2.connect(clientId, clientSecret);
```

### Step 4: Establish Connection

```javascript
await cuss2.connected;
console.log("Connected to CUSS2 platform!");
```

### Step 5: Component Integration

Access 30+ peripherals with event-driven architecture:

```javascript
cuss2.on('scanner.scan', (data) => {
  console.log('Scanned:', data.barcode);
});
```

### Step 6: Start Development

Build with fully typed interfaces and automatic reconnection:

```javascript
cuss2.device.btp.print(boardingPassData);  // Boarding pass printer
cuss2.device.scanner.read();               // Barcode scanner
```

---

## Angular Integration

For Angular applications, use the dedicated Angular library:

### Installation

```bash
npm install @elevation/cuss2-angular
```

### Module Setup

```typescript
import { Cuss2Module } from '@elevation/cuss2-angular';

@NgModule({
  imports: [
    Cuss2Module.forRoot({
      endpoint: 'https://api.sandbox.cuss2.dev',
      clientId: 'your-client-id',
      clientSecret: 'your-client-secret'
    })
  ]
})
export class AppModule { }
```

### Service Integration

```typescript
import { Component, OnInit } from '@angular/core';
import { Cuss2Service } from '@elevation/cuss2-angular';
import { Observable } from 'rxjs';

@Component({
  selector: 'app-checkin',
  template: `
    <div *ngIf="connectionStatus$ | async as status">
      Connection: {{ status }}
    </div>
    <button (click)="scanBarcode()" [disabled]="!isConnected">
      Scan Boarding Pass
    </button>
  `
})
export class CheckinComponent implements OnInit {
  connectionStatus$: Observable<string>;
  isConnected = false;

  constructor(private cuss2: Cuss2Service) {}

  ngOnInit() {
    this.connectionStatus$ = this.cuss2.connectionStatus$;

    this.cuss2.device.scanner.events$.subscribe(data => {
      console.log('Scanned:', data.barcode);
      this.processBoardingPass(data.barcode);
    });
  }

  async scanBarcode() {
    await this.cuss2.device.scanner.read();
  }
}
```

### Pre-built Components

```html
<!-- Device Status Component -->
<cuss2-device-status
  device="scanner"
  (statusChange)="onDeviceStatus($event)">
</cuss2-device-status>

<!-- Boarding Pass Printer Component -->
<cuss2-boarding-pass-printer
  [passengerData]="passenger"
  (printComplete)="onPrintComplete($event)"
  (printError)="onPrintError($event)">
</cuss2-boarding-pass-printer>

<!-- Event Feed Component -->
<cuss2-event-feed
  [maxEvents]="50"
  [filterTypes]="['scan', 'print']">
</cuss2-event-feed>

<!-- Application State Indicator -->
<cuss2-app-state
  [currentState]="appState"
  (stateChange)="onStateChange($event)">
</cuss2-app-state>
```

---

## Additional Resources

| Resource | Link | Description |
|----------|------|-------------|
| **API Documentation** | [GitHub Docs](https://github.com/elevationai/CUSS2-Sandbox-Docs) | Complete API reference and guides |
| **Test Examples** | [E2E Tests](https://github.com/elevationai/cuss2-e2e) | End-to-end testing scenarios |
| **Help Center** | [/cuss/help](/cuss/help) | FAQs and troubleshooting |
| **CUSS Standard** | [IATA CUSS](https://www.iata.org/en/programs/passenger/common-use/) | Official IATA CUSS documentation |

---

## Need Help?

- Check out our [documentation](https://github.com/elevationai/CUSS2-Sandbox-Docs)
- [Report an issue](https://github.com/elevationai/CUSS2-Sandbox/issues)

The CUSS2 Sandbox implements the IATA Common Use Self Service 2.0 standard for airport kiosk applications.
