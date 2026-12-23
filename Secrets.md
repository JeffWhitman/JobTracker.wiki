# Secrets

## The rule

Real secrets never go in Git. The committed `appsettings.json` contains placeholders only.

## Where real values live

- **Development:** .NET User Secrets, stored outside the project folder. Connection string, Entra Tenant ID, and Client ID.
- **IIS production:** `appsettings.Production.json` in the site folder on the server, created by hand, never committed. The deploy script preserves it across every deploy.

## What counts as a secret

- The SQL login password is a real secret. Never commit it, never screenshot it.
- Entra Tenant ID and Client ID are identifiers, not secrets, but they still stay out of the committed config. Placeholders in the repo, real values in User Secrets and production config.

## Local development notes

- The local SQL Server uses a self-signed certificate, so the connection string includes `TrustServerCertificate=True;`. Without it the app refuses the connection with a certificate-chain error.
- Each application gets its own SQL login password. One app's password never unlocks another.
