# Security and privacy

## Reporting a vulnerability

Do not post exploit details, private data, or credentials in a public issue. If private vulnerability reporting is enabled, use the repository's Security → Report a vulnerability feature. Otherwise contact the maintainer through a verified private channel listed on the GitHub profile, or open a public issue with only a request for private contact.

Please include the affected version, a minimal reproduction using synthetic data, impact, and any suggested mitigation. No response-time or reward is promised.

## Scope

- Local notification, call, and history processing.
- Android permissions and exposed components.
- Update transport, package integrity and release signing.
- Accidental disclosure in source, documentation or logs.

Do not test another person's device, account or data without permission.

## Release and data handling

Keep deployment credentials and signing files outside Git. Test with synthetic notifications. The app is designed to work locally and the alarm does not depend on network availability. See [permissions](docs/PERMISOS.md), [limitations](docs/LIMITACIONES.md), and [signing](docs/FIRMA.md).
