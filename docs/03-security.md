# Security Engineering

**Express Biltvätt — Production v1.0.183**

[Live Website](https://www.expressbiltvatt.se/)

## Browser Security

| Security control | Implementation |
|---|---|
| Content Security Policy (CSP) | Restricted resource loading |
| HTTP Strict Transport Security (HSTS) | Host-specific HTTPS enforcement for the www host; 365 days (31,536,000 seconds), without subdomain expansion or preload |
| Clickjacking protection | External framing blocked |
| MIME-type protection | `X-Content-Type-Options: nosniff` |
| Referrer Policy | `strict-origin-when-cross-origin` |
| Permissions Policy | Restricted browser permissions |
| Cross-Origin Resource Sharing (CORS) | Restricted cross-origin access |
| Insecure requests | Automatic upgrade to HTTPS |

## Security Contact

The public [security.txt](https://www.expressbiltvatt.se/.well-known/security.txt) file provides a security reporting contact and expiry information.

## Content Protection

- Secure content generation.
- Validation of external destinations.
- Controlled service and booking navigation.
- Protection against unintended executable content.

## Build & Release Security

- Isolated production environment.
- Protected deployment credentials.
- Dependency and artifact integrity verification.
- Automated security and regression checks.
- Controlled production releases.

## Security Architecture

The production website delivers static content through Cloudflare Pages, with security controls applied during build, release and browser execution.

External booking is handled by TimeCenter, without requiring direct access to an application database from the public website.

![Security architecture](../assets/diagrams/security-architecture.svg)

This public case study intentionally omits internal security mechanisms and sensitive operational configurations.
