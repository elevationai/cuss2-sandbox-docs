# CUSS2 Sandbox User Guide

A comprehensive guide for using the CUSS2 Sandbox from scratch.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Core Concepts](#core-concepts)
4. [Applications](#applications)
5. [Contexts](#contexts)
6. [Components (Devices)](#components-devices)
7. [Launching & Testing](#launching--testing)
8. [Device Simulation](#device-simulation)
9. [Event Feed](#event-feed)
10. [Visibility & Sharing](#visibility--sharing)
11. [Integration Guide](#integration-guide)
12. [Troubleshooting](#troubleshooting)

---

## Introduction

### What is CUSS2?

CUSS (Common Use Self Service) is an IATA standard for airport self-service kiosks. CUSS 2.0 is the modern, web-based evolution of this standard, enabling airlines and airports to deploy common-use kiosk applications.

### What is the CUSS2 Sandbox?

The CUSS2 Sandbox is a complete testing environment that simulates real airport kiosk hardware and the CUSS 2.0 platform. It allows developers to:

- Build and test CUSS2 applications without physical hardware
- Simulate all 14 standard CUSS2 device types
- Test application state transitions and device interactions
- Validate integration before deploying to production kiosks

---

## Getting Started

### Step 1: Create an Account

1. Navigate to the CUSS2 Sandbox
2. Enter your email address
3. Check your email for a 6-digit verification code
4. Enter the code to complete authentication
5. New users will complete a signup form with name and company information

### Step 2: Complete Onboarding

After logging in, you'll see the onboarding page which provides:
- Quick start instructions
- Test application template
- Code examples for integration

### Step 3: Explore the Interface

The main navigation includes:
- **Launch** - Run and test your applications
- **Applications** - Manage your CUSS2 applications
- **Contexts** - Configure hardware contexts
- **Components** - View and manage device components

---

## Core Concepts

### Applications

A **CUSS2 Application** represents your airline or service provider's check-in application. Each application has:
- **Application Name**: Display name for your app
- **Company Code**: Your IATA or organization code
- **Client ID/Secret**: OAuth credentials for authentication
- **URL**: Where your application is hosted
- **Context**: The hardware configuration it uses

### Contexts

A **Context** defines what hardware (devices/peripherals) an application can access. Think of it as a "hardware profile" for a kiosk. Contexts contain:
- A collection of components (devices)
- Configuration for each device (active status, event codes)
- Visibility settings (who can use this context)

### Components

**Components** are individual devices/peripherals that can be attached to a kiosk:
- Printers (boarding pass, bag tags)
- Scanners (barcode readers)
- Card readers (payment, loyalty cards)
- Baggage handling (scales, belts)
- And more...

---

## Applications

### Viewing Applications

Navigate to **Applications** to see all applications you have access to:
- **Your applications**: Apps you created
- **Organization applications**: Apps shared by your organization
- **Test Application**: Pre-configured demo app (if available)

### Creating an Application

1. Click **Add New App**
2. Fill in the required fields:
   - **Application Name**: Give your app a descriptive name
   - **Company Code**: Your IATA airline code or company identifier
   - **Client ID**: Unique identifier for OAuth (must be unique across all apps)
   - **App URL**: The URL where your CUSS2 application is hosted
3. Configure optional settings:
   - **Logo URL**: URL to your application's logo
   - **Brand**: Brand name override
   - **Visibility**: Organization (shared) or Private
   - **Accessibility**: Enable accessibility features
4. Select a **Context** (hardware configuration)
5. Click **Create Application**

### Editing an Application

1. Click the edit icon on any application row
2. Modify fields as needed
3. Click **Update Application**

Note: You can only edit applications you created.

### Deleting an Application

1. Click the delete icon on any application row
2. Confirm deletion

Note: You can only delete applications you created.

---

## Contexts

### Understanding Context Types

Contexts are divided into two categories:

#### Predefined Contexts (Read-Only)
- **System Contexts**: Built-in configurations provided by the platform
- **Vendor Contexts**: Configurations provided by hardware vendors (Embross, IER, SITA)

These cannot be modified but can be used by your applications.

#### Custom Contexts (Editable)
- **Organization Contexts**: Shared with your organization
- **Private Contexts**: Only visible to you

### Creating a Custom Context

1. Navigate to **Contexts**
2. Click **Add Context**
3. Enter a **Context Name**
4. Set **Visibility** (Organization or Private)
5. Add components by clicking **Add Component**:
   - Select a device from the dropdown
   - Set the **Status** (active, inactive, error, maintenance)
   - Set the **Event Code** for how the device reports events
   - Toggle **Active** checkbox
6. Add as many components as needed
7. Click **Create Context**

### Filtering Contexts

Use the filter dropdowns to narrow your view:
- **Predefined**: Filter by System or Vendor
- **Custom**: Filter by Organization or Private

---

## Components (Devices)

### System Components

The platform provides 14 standard CUSS2 device types as system components:

| Category | Devices |
|----------|---------|
| **Communication** | Announce (speakers), Headset |
| **Printing** | ATB (Boarding Pass Printer), BTP (Bag Tag Printer) |
| **Input** | KeyPad, Scanner (barcode), RFID Reader, Document Reader, Payment Card Reader |
| **Baggage** | Insertion Belt, Parking Belt, Verification Belt, Scale |
| **Application** | CUSS 2.0 App Launcher (CLA) |

System components are:
- **Read-only**: Cannot be modified or deleted
- **Shared**: Available to all organizations
- **Pre-configured**: Optimal settings out-of-the-box

### Custom Components

You can create custom components with specific configurations:

1. Navigate to **Components**
2. Click **Add Component**
3. Configure the component settings
4. Set visibility and save

---

## Launching & Testing

### Starting an Application

1. Navigate to **Launch**
2. Select your application from the grid
3. You'll see the **Application Instance** panel with:
   - Current **Application State** (OFFLINE, AVAILABLE, ACTIVE, etc.)
   - **Hardware Configuration** (context) selector
   - **Application URL**
   - **Brand Override** option
   - **Accessibility** toggle

### Application States

CUSS2 applications go through several states:

| State | Description |
|-------|-------------|
| **OFFLINE** | Application is not connected |
| **AVAILABLE** | Application is connected and ready |
| **ACTIVE** | Application is currently in use |
| **UNAVAILABLE** | Application is connected but not accepting sessions |

### Changing Hardware Configuration

1. Use the **Hardware Configuration** dropdown to select a different context
2. The application will reload with the new device configuration

### Launching the Application

Click the primary action button (e.g., "Launch Application") to:
1. Open the application in a new window/iframe
2. Connect to the CUSS2 platform
3. Access the configured devices

---

## Device Simulation

### Accessing Device Controls

When an application is launched with a context:
1. A **device navigation rail** appears showing all available devices
2. Click any device to open its control panel

### Device Control Panel

Each device panel includes:
- **Device Status**: Current state of the device
- **Device Controls**: Buttons to trigger device actions
- **Custom Input Forms**: (for some devices) Input test data

### Scanner (Barcode Reader)

The scanner allows you to generate test boarding pass barcodes:

1. Open the Scanner device panel
2. Fill in the **Custom Barcode** form:
   - First Name
   - Last Name
   - Record Locator (PNR)
   - Flight Date
3. Click **Generate Barcode**
4. The barcode data is sent to your application

### Printers (ATB/BTP)

Printer device panels show:
- Device status and controls
- Print queue information
- Print preview capabilities

### Bag Tag Printer (BTP)

Use for testing bag tag printing workflows:
- Enable/disable the printer
- View print jobs sent by your application
- Simulate paper jams or printer errors

### Payment Card Reader

Test payment flows by:
- Simulating card swipes
- Testing different card types
- Simulating declined transactions

### Baggage Scale

Simulate bag weighing:
- Set custom weight values
- Test overweight scenarios
- Trigger scale events

### Baggage Belts

Test baggage handling:
- **Insertion Belt**: Where bags are placed
- **Parking Belt**: Where bags wait for processing
- **Verification Belt**: Final verification before dispatch

---

## Event Feed

### Understanding the Event Feed

The **Event Feed** panel shows real-time communication between your application and the CUSS2 platform.

### Event Feed Columns

| Column | Description |
|--------|-------------|
| **Application** | The application receiving/sending the event |
| **Event** | The event handling code (READY, DATA, ERROR, etc.) |
| **StatusCode** | Result status (OK, ERROR, etc.) |
| **FunctionName** | The function that triggered the event |

### Controlling the Event Feed

- **Play/Pause**: Toggle real-time updates
- Events are logged chronologically
- Useful for debugging application behavior

---

## Visibility & Sharing

### Visibility Levels

| Level | Description |
|-------|-------------|
| **System** | Platform-managed, available to all (read-only) |
| **Vendor** | Vendor-provided configurations (read-only) |
| **Organization** | Shared with all members of your organization |
| **Private** | Only visible to you |

### Who Can Edit?

- **System/Vendor**: Only administrators
- **Organization/Private**: Only the creator

### Sharing Best Practices

- Use **Organization** visibility for team collaboration
- Use **Private** for personal testing configurations
- Leverage **Predefined** contexts when possible

---

## Integration Guide

### Authentication Flow

1. **Get Credentials**: Retrieve your `CLIENT-ID` and `CLIENT-SECRET` from the application settings
2. **OAuth Token**: Request an access token from `/oauth/token`
3. **WebSocket Connection**: Connect to `/platform/subscribe` with your token
4. **Ready to Operate**: Your application can now communicate with devices

### Using the TypeScript Library

```bash
npm install @cuss/cuss2-ts
```

```typescript
import { Cuss2 } from "@cuss/cuss2-ts";

// Connect with credentials
const cuss2 = await Cuss2.connect(clientId, clientSecret);
await cuss2.connected;

// Listen to device events
cuss2.on('scanner.scan', (data) => {
  console.log('Barcode scanned:', data.barcode);
});

// Interact with devices
await cuss2.device.btp.print(bagTagData);
await cuss2.device.scanner.read();
```

### Using the Angular Library

```bash
npm install @elevation/cuss2-angular
```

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

```typescript
@Component({...})
export class CheckinComponent {
  constructor(private cuss2: Cuss2Service) {
    this.cuss2.device.scanner.events$.subscribe(data => {
      this.processBoardingPass(data.barcode);
    });
  }
}
```

### Test Application URL

Use the test application URL to quickly test your configuration:

```
https://ts.cuss2.dev/examples/tester.html?CLIENT-ID={your-client-id}&CLIENT-SECRET={your-secret}&CUSS-WSS=https://api.sandbox.cuss2.dev/platform/subscribe&OAUTH-URL=https://api.sandbox.cuss2.dev/oauth/token
```

---

## Troubleshooting

### Application Won't Connect

1. **Check credentials**: Ensure CLIENT-ID and CLIENT-SECRET are correct
2. **Verify URL**: Make sure the CUSS-WSS and OAUTH-URL are correct
3. **Check context**: Ensure a valid context is assigned to your application
4. **Browser console**: Check for WebSocket connection errors

### Devices Not Appearing

1. **Context assigned?**: Verify a context is selected for your application
2. **Components added?**: Check that the context has components configured
3. **Components active?**: Ensure components are marked as "active" in the context

### Events Not Firing

1. **Event feed paused?**: Check if the event feed is playing
2. **Application state**: Ensure your application is in ACTIVE state
3. **Device status**: Verify the target device is in an active state

### Cannot Edit Resource

- **System/Vendor resources**: These are read-only by design
- **Not the creator**: Only the resource creator can edit it
- **Organization visibility**: Others can view but not edit

### Rate Limiting

If you're being rate-limited:
- Wait for the cooldown period
- Reduce request frequency
- Contact support for higher limits

---

## Additional Resources

| Resource | Link |
|----------|------|
| API Documentation | [GitHub Docs](https://github.com/elevationai/CUSS2-Sandbox-Docs) |
| E2E Test Examples | [cuss2-e2e](https://github.com/elevationai/cuss2-e2e) |
| IATA CUSS Standard | [IATA Common Use](https://www.iata.org/en/programs/passenger/common-use/) |
| Report Issues | [GitHub Issues](https://github.com/elevationai/CUSS2-Sandbox/issues) |

---

## Glossary

| Term | Definition |
|------|------------|
| **ATB** | Automated Ticket and Boarding pass printer |
| **BTP** | Bag Tag Printer |
| **CLA** | CUSS Launcher Application |
| **Context** | Hardware configuration profile for a kiosk |
| **CUSS** | Common Use Self Service |
| **PNR** | Passenger Name Record (booking reference) |
| **RFID** | Radio-Frequency Identification reader |
| **SBD** | Self Bag Drop (baggage handling system) |

---

*The CUSS2 Sandbox implements the IATA Common Use Self Service 2.0 standard for airport kiosk applications.*
