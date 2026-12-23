# AnalyzerLink

**Laboratory connectivity. Simplified.**

AnalyzerLink is a Windows desktop middleware application that connects laboratory analyzers with laboratory information systems (LIS), LIMS, and compatible healthcare systems. It provides a central workspace for analyzer connections, work orders, test results, and automated data exchange.

[Website](https://analyzerlink.pages.dev/) · [Download](https://analyzerlink.pages.dev/download) · [Analyzer catalog](https://analyzerlink.pages.dev/analyzers) · [Plans](https://analyzerlink.pages.dev/plans) · [Setup guide](https://analyzerlink.pages.dev/docs)

## Key features

- **Analyzer connectivity** — Manage multiple analyzer models and connections from one workstation.
- **Work orders and results** — Exchange test orders and results, with barcode-based workflows and support for bidirectional and unidirectional instruments.
- **LIS integration** — Configure API-based result delivery and work-order exchange with flexible field mapping.
- **Live monitoring** — View connection status, analyzer activity, pending orders, results received today, and LIS upload issues.
- **Delivery tracking** — Monitor delivery status, inspect integration logs, and retry failed uploads when appropriate.
- **Access and licensing** — Manage local user accounts, permissions, audit history, and workstation-based license activation.

## Communication

| Method | Purpose |
| --- | --- |
| TCP/IP | Network communication using the analyzer's supported client or server mode |
| Serial / COM | Direct serial communication with compatible instruments |
| File-based | Exchange data using supported analyzer file formats |
| ASTM, HL7 and custom protocols | Process instrument messages according to the registered model |

Supported connections, protocols, and communication directions depend on the analyzer model. Browse the [analyzer catalog](https://analyzerlink.pages.dev/analyzers) to check compatibility.

## LIS integration

AnalyzerLink supports two API integration modes.

| Mode | How it works |
| --- | --- |
| **LIS API** | AnalyzerLink calls the LIS's configured endpoints to retrieve work orders and send results. |
| **AnalyzerLink API** | The LIS calls AnalyzerLink's API to submit work orders and retrieve results. |

Select the mode that matches your LIS integration. Only one API mode is active at a time.

### Typical workflow

```text
LIS / LIMS
    |       ^
 Work     Results
 orders     |
    v       |
 AnalyzerLink
    |       ^
    v       |
 Laboratory analyzer
```

For supported unidirectional analyzers, AnalyzerLink receives results according to the device's communication capabilities.

## Who is it for?

- Hospitals, diagnostic centers, pathology laboratories, and clinics
- LIS/LIMS vendors and healthcare software providers
- Laboratory IT, medical device integration, and automation teams

## Getting started

1. [Check your analyzer model](https://analyzerlink.pages.dev/analyzers).
2. Download the signed Windows installer from the [AnalyzerLink download page](https://analyzerlink.pages.dev/download) or this repository's **Releases** section.
3. Install AnalyzerLink on the analyzer workstation and complete license activation.
4. Configure the workstation profile, database, and local administrator account.
5. Add your analyzer connections and configure the appropriate LIS integration mode.

The installer filename follows the format `AnalyzerLink-Setup-1.0.0.exe`.

### Deployment requirements

- Compatible Windows workstation or Windows Server with administrator access
- Network, serial, or file-based connection to the supported analyzer
- PostgreSQL database for production use
- Access to a compatible LIS endpoint or configured AnalyzerLink API
- Valid workstation license or Free Tier activation

For setup instructions, visit the [setup guide](https://analyzerlink.pages.dev/docs).

## Plans and licensing

AnalyzerLink offers a **14-day Free Tier** and paid plans based on analyzer entitlements and connection capacity. Choose the plan that fits your laboratory's deployment.

[View plans and pricing](https://analyzerlink.pages.dev/plans) · [Contact and licensing](https://analyzerlink.pages.dev/request)

## Support

For analyzer compatibility, licensing, setup, and technical assistance, contact AnalyzerLink.

- Email [analyzerlink.support@gmail.com](mailto:analyzerlink.support@gmail.com)
- WhatsApp [+977 9716827389](https://wa.me/9779716827389)

## Compatibility

Integration capabilities vary by instrument model, firmware, communication protocol, and the connected healthcare system. Additional configuration or vendor-specific integration may be required.
