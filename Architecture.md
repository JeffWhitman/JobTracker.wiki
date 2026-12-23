# Architecture

## Stack

- ASP.NET Core MVC, .NET 10
- Entity Framework Core with SQL Server
- Bootstrap and jQuery, floating-label forms
- Microsoft.Identity.Web for Entra ID sign-in

## Layers

Request flow: **Controller -> Service -> Repository -> EF Core DbContext -> SQL Server**

- **Controllers** handle HTTP, authorization attributes, and view models.
- **Services** hold business rules (for example, which applications count as follow-ups due).
- **Repositories** own the EF Core queries.
- **Models** are plain entities: `JobApplication` and its child `InterviewEvent`.

Keeping the layers separate means each piece can be read and tested on its own, and the controllers stay thin.

## Authorization shape

- Viewing requires sign-in.
- Create and edit require the Editor or Admin role.
- Delete requires Admin.
- Buttons are hidden when the signed-in user lacks the role, but the controller attributes are the real lock. Hidden buttons are cosmetics; attributes enforce.
