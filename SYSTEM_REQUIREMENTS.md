
## System Requirements

**Guardian Password Manager — v0.4.0 Beta 1**

> [!IMPORTANT]
> Guardian is currently in beta. System requirements and platform
> compatibility may change as development and testing continue.

### Windows Requirements

| Component | Requirement |
| --- | --- |
| Operating System | Windows 11 (supported release recommended) |
| Processor | 64-bit Intel or AMD processor (x64) |
| Architecture | Windows x64 |
| Runtime | .NET 10 (x64) |
| Dependencies | Microsoft Visual C++ Redistributable (x64) |
| Display | Space for a 1200 × 600 application window |
| RAM | Minimum requirement not yet established |
| Storage | Sufficient space for the application, vaults and backups |
| Permissions | Write access to the user profile and backup directory |

- Compatibility with individual Windows editions is still being validated.
- Higher display scaling may require additional screen space.
- Keep all files supplied with the application together.
- If Guardian cannot load its encryption library at startup, install or
  repair the Microsoft Visual C++ Redistributable (x64).

### .NET Runtime

Guardian Password Manager uses **.NET 10**.

- If the application package includes the runtime, no separate
  installation is required.
- Otherwise, install the x64 .NET 10 Runtime requested by the application.
- The .NET SDK is not required for normal use.

### Memory and Storage

Minimum RAM and installation-space requirements have not yet been
established for this beta.

Actual resource usage depends on the application package, vault size
and any browser running alongside Guardian.

### Optional Features

| Feature | Additional Requirements |
| --- | --- |
| Windows Hello | Windows Hello configured and a vault converted to the new key format |
| Remote Desktop | Windows |
| PuTTY | Windows and a separate PuTTY installation |
| SSH | OpenSSH client |
| Signed Backups | Operating system support for ML-DSA signatures |

> [!NOTE]
> Windows Hello cannot be combined with a key file.
> On systems without ML-DSA support, backups remain encrypted but
> are saved without a digital signature.

### Browser Extension

The Guardian browser extension requires the matching desktop application
to be installed and running on the same computer.

#### Browser Compatibility

| Browser | Status |
| --- | --- |
| Google Chrome | Beta testing |
| Microsoft Edge | Beta testing |
| Brave | Beta testing |
| Opera | Beta testing |
| Mozilla Firefox (128+) | Experimental / Not fully validated |
| Safari | Not included |

#### Extension Requirements

- Install and enable the Guardian browser extension.
- Complete the desktop connection setup.
- Keep Guardian Password Manager running while using the extension.
- Approve credential filling through the desktop application.
- Use HTTPS websites or local computer addresses.
- Administrator approval may be required on managed computers.

Browser-specific compatibility and website support are still being tested.

The Firefox extension is not currently distributed through Mozilla.

### Internet Access

A continuous internet connection is **not required** for:

- Local vault access
- Password generation
- Manual backups

Internet access is required to download the application, install required
runtime components and access online websites.

### Platform Compatibility

| Platform | Architecture | Status |
| --- | --- | --- |
| Windows | x64 | Beta testing |
| Windows | ARM64 (Native) | Not currently targeted |
| Linux | x64 | In development |
| macOS | Apple Silicon (ARM64) | In development |
| macOS | Intel (x64) | Not currently targeted |

Linux and macOS installation requirements and ready-to-use packages
have not yet been fully validated for Beta 1.

#### Linux Dependencies

Linux builds require **OpenSSL 3** (`libcrypto.so.3`).

For Ubuntu 22.04 and Debian 12, the required library is available
through the `libssl3` package.

#### macOS Dependencies

macOS builds currently require **OpenSSL 3**, installed through Homebrew
using the `openssl@3` package.

> [!WARNING]
> Windows builds are not compatible with Linux or macOS.
> Use the appropriate platform-specific build when available.

### Official Runtime Downloads

- [Microsoft .NET — Supported Windows Versions](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
- [.NET 10 Runtime Downloads](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

### Before You Start

> [!CAUTION]
> Guardian Password Manager is currently beta software.
> Always keep an encrypted backup of your vault and retain your
> master password. Compatibility, functionality and system
> requirements may change in future releases.
