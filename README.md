# Alan Movies

A movie catalog web application built with ASP.NET Core MVC as part of the CSE 325 coursework at BYU-Idaho. It demonstrates the MVC pattern, Entity Framework Core with SQLite, data annotations for validation, and LINQ-based filtering.

## Features

- Browse a list of movies with title, release date, genre, price, and rating
- Filter movies by genre, release year (year or newer), and title search
- Full CRUD: create, view details, edit, and delete movies
- Client- and server-side validation via data annotations
- Seed data loaded automatically on first run

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core MVC (.NET 10) |
| ORM | Entity Framework Core 10 |
| Database | SQLite (`MvcMovie.db`) |
| UI | Razor Views, Bootstrap 5, Bootstrap Icons |

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

## Getting Started

1. **Clone or navigate to the project folder:**

   ```bash
   cd path/to/MvcMovie
   ```

2. **Restore dependencies:**

   ```bash
   dotnet restore
   ```

3. **Apply database migrations:**

   ```bash
   dotnet ef database update
   ```

   > The database is seeded automatically with sample movies on first run if the table is empty.

4. **Run the application:**

   ```bash
   dotnet run
   ```

5. **Open in your browser:**

   - HTTP: [http://localhost:5077](http://localhost:5077)
   - HTTPS: [https://localhost:7288](https://localhost:7288)

   Navigate to `/Movies` to see the movie list.

## Useful Commands

| Task | Command |
|---|---|
| Run with hot reload | `dotnet watch run` |
| Add a new migration | `dotnet ef migrations add <Name>` |
| Apply migrations | `dotnet ef database update` |
| Build only | `dotnet build` |
