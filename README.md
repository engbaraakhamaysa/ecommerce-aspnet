# E-Commerce Graduation Project — ASP.NET Core

The web application and server-side component of my Computer Systems Engineering graduation project at Arab American University (AAUP).

The broader graduation project explored e-commerce experiences with 3D product visualization and virtual reality. This repository contains the ASP.NET Core MVC storefront and administrative application.

**Related repository:** [E-Commerce Graduation Project — Flutter](https://github.com/engbaraakhamaysa/ecommerce-flutter)

## Features in This Repository

- Customer storefront with product and category browsing.
- Shopping cart, checkout, order confirmation, and quantity management.
- Administrative dashboard and product, category, user, and order management.
- User authentication and authorization using ASP.NET Core Identity.
- SQL Server persistence with Entity Framework Core and database migrations.
- Repository and Unit of Work patterns for database operations.
- Stripe payment integration code.

## Tech Stack

- C#, ASP.NET Core MVC (.NET 7), Razor views
- Entity Framework Core, SQL Server
- ASP.NET Core Identity
- Bootstrap and JavaScript
- Stripe SDK

## Solution Architecture

~~~mermaid
flowchart TD
    U[Customer / Administrator] --> W[myshop.Web — MVC and Razor]
    W --> D[myshop.DataAccess — repositories and Unit of Work]
    D --> S[(SQL Server)]
    W --> E[myshop.Entities — models and interfaces]
    D --> E
    W --> T[myshop.Utilities — shared helpers]
~~~

## Project Structure

~~~text
myshop.sln
├── myshop.Web/         # MVC controllers, Razor views, Identity, static files
├── myshop.DataAccess/  # DbContext, repositories, database migrations
├── myshop.Entities/    # Domain models, repository interfaces, view models
└── myshop.Utilities/   # Shared supporting utilities
~~~

## Local Setup

The source targets .NET 7. It requires a compatible .NET SDK, SQL Server, and local configuration for the database and payment integration. Review the configuration in `myshop.Web/Program.cs`.

1. Clone the repository and restore the solution.

~~~bash
git clone https://github.com/engbaraakhamaysa/ecommerce-aspnet.git
cd ecommerce-aspnet
dotnet restore myshop.sln
~~~

2. Supply a local configuration for `ConnectionStrings:DefaultConnection` and the Stripe configuration (the `stripe` section). Use your own development/test credentials and keep them outside version control.
3. Apply the included Entity Framework Core migrations to a dedicated development database, using compatible EF Core tooling.

~~~bash
dotnet ef database update --project myshop.DataAccess --startup-project myshop.Web
~~~

4. Run the web project after configuration.

~~~bash
dotnet run --project myshop.Web
~~~

The application does not have a ready-to-use committed local configuration in this snapshot. Do not connect to a production database or payment account for demonstration.

## My Contribution

My primary responsibility in the graduation project was server-side development. I also worked on a Flutter mobile application as an additional contribution.

## Project Scope

This repository documents the conventional commerce web application included in the graduation project. The 3D/VR functionality belongs to the broader graduation-project scope; a complete 3D/VR implementation or integration is not present in this published code snapshot.
