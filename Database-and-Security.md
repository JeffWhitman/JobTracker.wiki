# Database and Security

## Database

- SQL Server database `JobTrackerDb`
- Tables: `JobApplications`, `InterviewEvents`
- Setup is three numbered, idempotent scripts in the `sql/` folder: create database and tables, create login/user/role, seed fictional data.

## Least-privilege SQL login

The application does not connect as `sa` or as a Windows administrator. It connects as a dedicated SQL login:

- Login `jobtracker_app_login` (server level)
- User `jobtracker_app_user` (database level)
- Role `JobTrackerAppRole` with only SELECT, INSERT, UPDATE, DELETE on the two application tables

If the connection string ever leaked, the damage is limited to those two tables. The login cannot drop tables, read other databases, or administer the server.

Mixed-mode authentication must be enabled on the SQL Server instance for SQL logins to work.

## Entra ID roles

App Roles `Admin`, `Editor`, and `Viewer` are defined in the Entra app registration and assigned in Enterprise applications. The role values in Entra must match the constants in code exactly. Entra supplies the role claims at sign-in; the application decides what each role may do.
