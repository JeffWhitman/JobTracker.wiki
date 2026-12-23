# Troubleshooting

Traps already paid for, so they only have to be paid once.

| Symptom | Cause | Fix |
|---|---|---|
| Login failed for user 'jobtracker_app_login' | Password mismatch, or mixed mode off | Match the login password in User Secrets / production config; enable mixed-mode authentication and restart SQL Server |
| Certificate chain not trusted | Local SQL Server self-signed certificate | Add `TrustServerCertificate=True;` to the connection string |
| AADSTS50011 redirect URI mismatch | Return address not registered | Add the exact URI (port included) under Authentication, Web redirect URIs. Sign-in and sign-out, for both the Visual Studio port and the IIS port |
| AADSTS700054 id_token not enabled | ID tokens checkbox unchecked | Authentication, Settings tab, check ID tokens, Save |
| Access Denied after sign-in | No role assigned, or Default Access instead of Admin | Enterprise applications, Users and groups, assign Admin; sign out and back in |
| Deploy script will not run, not digitally signed | Execution policy / internet tag on the file | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, then `Unblock-File` on the script |
| Runner configuration hangs with no questions | PowerShell ISE hides prompts | Use plain Command Prompt as Administrator |
| Invoke-WebRequest not recognized in Command Prompt | GitHub download commands are PowerShell | Run them in PowerShell, then return to Command Prompt for `config.cmd` |
| Workflow queued forever | Runner window closed | Start `run.cmd` elevated; queued pushes run when it connects |
| Cannot save into C:\inetpub | Folder requires Administrator rights | Run Notepad as Administrator, or save elsewhere and move the file from an elevated prompt |
