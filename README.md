
# Guardian Password Manager


![Version](https://img.shields.io/badge/version-0.4.0_Beta_1-blue)
![Status](https://img.shields.io/badge/status-beta-orange)
![Windows](https://img.shields.io/badge/Windows_x64-Beta-0078D4)
![Linux](https://img.shields.io/badge/Linux_x64-In_Development-orange?logo=linux)
![macOS](https://img.shields.io/badge/macOS_ARM64-In_Development-orange?logo=apple)
![Runtime](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![Post-Quantum](https://img.shields.io/badge/Post--Quantum-ML--DSA-7C3AED)


Guardian Password Manager is a local password management application
designed with a focus on privacy, usability, and data protection.

Guardian allows users to store, manage, and generate passwords using
an encrypted local vault. It combines password management with
optional browser integration, authentication features, remote access
integration, and encrypted backups.

> [!WARNING]
> **Beta Software - v0.4.0 Beta 1**
>
> Guardian Password Manager is currently under active development.
> Bugs, unexpected behavior, and compatibility issues may occur.
>
> Always keep an encrypted backup of your vault and retain your
> master password. Do not rely on Guardian as the sole storage
> solution for critical credentials during the beta phase.
>
> Features, system requirements, and compatibility may change
> in future releases.

## Features

### Password Management

- **Encrypted Local Vault:** Store passwords and account information
  in an encrypted local vault.
- **Master Password Protection:** Protect access to your vault
  with a master password.
- **Password Generator:** Generate strong, random passwords
  for your accounts.
- **Key File Support:** Use a key file as an additional
  authentication mechanism.
- **Offline Access:** Access your local vault without requiring
  a continuous internet connection.

### Authentication

- Windows Hello integration on supported Windows systems.
- User-approved credential filling through the browser extension.
- Key file support for compatible vault configurations.

Windows Hello requires a compatible vault key format and cannot
be combined with a key file.

### Browser Integration

Guardian provides an optional browser extension that communicates
with the desktop application.

Current browser compatibility:

| Browser | Status |
| --- | --- |
| Google Chrome | Beta testing |
| Microsoft Edge | Beta testing |
| Brave | Beta testing |
| Opera | Beta testing |
| Mozilla Firefox (128+) | Experimental |
| Safari | Not currently supported |

The desktop application must remain open while using the extension.
Credential filling requires user approval and is restricted to HTTPS
pages and local computer addresses.

Browser-specific compatibility is still being validated.

### Remote Access Integration

Guardian supports optional integrations for remote access:

- Remote Desktop
- PuTTY
- SSH through the OpenSSH client

Some integrations require additional software or a supported
operating system.

### Backup and Data Protection

- Encrypted vault backups.
- Manual backups without an internet connection.
- Digitally signed backups on supported operating systems.
- Post-quantum digital signatures using ML-DSA.

On systems without ML-DSA support, backups remain encrypted
but are saved without a digital signature.

## Post-Quantum Cryptography

Guardian Password Manager incorporates post-quantum cryptography
through ML-DSA (Module-Lattice-Based Digital Signature Algorithm),
standardized by the National Institute of Standards and Technology
(NIST) under FIPS 204.

ML-DSA is used to support backup authenticity and integrity
on compatible operating systems.

- Post-quantum digital signature support.
- ML-DSA-based backup signing.
- Encrypted backups on systems without ML-DSA support.

> [!NOTE]
> Post-quantum signature support applies specifically to backup
> signing and verification. It does not imply that the entire
> application is quantum-resistant.

Learn more about the standard:
[NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final).

## Platform Compatibility

| Platform | Architecture | Status |
| --- | --- | --- |
| Windows | x64 | Beta testing |
| Linux | x64 | In development |
| macOS | Apple Silicon (ARM64) | In development |
| Windows | ARM64 (Native) | Not currently targeted |
| macOS | Intel (x64) | Not currently targeted |

Linux and macOS builds and installation requirements have not
yet been fully validated for Beta 1.

## Download

Visit the official GitHub Releases page to find available
Guardian Password Manager builds.

[Download Guardian Password Manager](https://github.com/Artegama/Guardian/releases)

## System Requirements

### Windows

- Windows 11 (a supported release is recommended).
- 64-bit Intel or AMD processor.
- .NET 10 Runtime (if not included in the application package).
- Microsoft Visual C++ Redistributable (x64).
- Sufficient display space for a 1200 × 600 application window.
- Sufficient storage for the application, vault data, and backups.

Minimum RAM and installation-space requirements have not yet
been established for this beta.

For detailed requirements, platform compatibility, dependencies,
and optional features, see:

[System Requirements](SYSTEM_REQUIREMENTS.md)

## Getting Started

1. Download the appropriate Guardian build from GitHub Releases.
2. Install or extract the application.
3. Launch Guardian Password Manager.
4. Create a strong master password.
5. Set up your vault and start adding your credentials.
6. Create an encrypted backup of your vault.

> [!IMPORTANT]
> Keep your master password in a safe place and maintain
> encrypted backups of your vault.

## Privacy and Offline Access

Guardian is designed around local vault management.

A continuous internet connection is not required for:

- Local vault access.
- Password generation.
- Manual backups.

Internet access is required to download the application,
obtain required runtime components, and access online websites.

## Security

Guardian is designed to protect stored credentials through
encryption, authentication mechanisms, and local vault management.

Security is an ongoing part of the development process.
Users are encouraged to keep their operating systems up to date,
use strong master passwords, and maintain encrypted backups.

No software can guarantee absolute security.

## Development Status

Guardian Password Manager is currently in beta.

Development and testing are ongoing, with a focus on:

- Security and reliability.
- Application stability.
- Platform compatibility.
- Browser integration.
- User experience.

Features, behavior, and system requirements may change
as development continues.

## Contact and Support

Feedback, suggestions, bug reports, and compatibility reports
are welcome and help improve Guardian Password Manager.

For general inquiries, technical support, feature requests,
or bug reports, please contact:

**Email:** [info@artegama.com](mailto:info@artegama.com)

### Security Vulnerability Reporting

If you discover a potential security vulnerability in Guardian,
please report it privately via email.

Responsible disclosure is encouraged to help protect users
and improve the security of the application.

> [!CAUTION]
> Never include passwords, master passwords, encryption keys,
> vault files, backup files, or other sensitive information
> in support requests or vulnerability reports.


## Disclaimer

Guardian Password Manager is a personal password management
application designed with security and privacy in mind.

While efforts are made to protect user data, no software or
security system can guarantee absolute security, reliability,
or protection against every possible threat.

Guardian is currently beta software and may contain bugs,
unexpected behavior, or compatibility issues.

Users are responsible for maintaining encrypted backups,
protecting their master passwords, and evaluating the
application's suitability for their individual needs.

Use Guardian Password Manager at your own risk.
