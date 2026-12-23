# Deployment and CI/CD

## Local IIS

The app runs on local IIS at `http://localhost:8081`:

- Site and app pool both named `JobTracker`
- App pool: No Managed Code (the ASP.NET Core Hosting Bundle provides the runtime)
- Physical path `C:\inetpub\JobTracker`
- App pool identity granted read/execute on the site folder

## The pipeline

Pushing to `main` triggers a GitHub Actions workflow (`.github/workflows/deploy-local-iis.yml`) on a self-hosted Windows runner:

1. Checkout
2. Restore and Release build
3. Package vulnerability check (visible, non-blocking)
4. Publish to a staging folder
5. Deploy script: stop app pool, robocopy into the IIS folder preserving `appsettings.Production.json`, restart app pool
6. Health check with curl, passing on HTTP 200 or 302

The 302 is the redirect to Entra sign-in. It proves the app is up and security is on. An earlier version of the health check used Invoke-WebRequest, which hid the 302 and made a healthy site look dead. curl reports it honestly.

## Runner notes

- Each repository gets its own self-hosted runner registration.
- The runner runs interactively (`run.cmd` in an Administrator window). Deploys happen while that window is open; pushes queue safely while it is closed.
- GitHub's runner download commands are PowerShell. The runner's own configuration questions need plain Command Prompt, because PowerShell ISE hides the interactive prompts.
- PowerShell execution policy must allow local scripts: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.

## Issues

Work is tracked as GitHub Issues and closed by commits, for example a commit message containing `Fixes #3` closes issue 3 automatically and links the commit to the issue.
