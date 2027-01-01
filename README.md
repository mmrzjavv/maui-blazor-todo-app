# .NET MAUI Blazor Hybrid Todo App

A cross-platform **todo app** built with **.NET MAUI Blazor Hybrid** and **SQLite**, using a generic repository and unit-of-work pattern for data access. Targets Android, iOS, Mac Catalyst and Windows.

## Features

- List todo items with their completion status.
- Add a new todo item.
- Mark items as completed or not completed.
- Edit a todo title in a modal dialog.
- Delete todo items.
- Todos are stored locally in a SQLite database (`TodoApp.db`) in the app data folder.

## Tech stack

| Area | Technology |
|------|------------|
| Framework | .NET 8 MAUI, Blazor Hybrid (BlazorWebView) |
| UI | Razor components, Bootstrap |
| Storage | SQLite (sqlite-net-pcl) |
| Patterns | Generic repository, unit of work |

## Architecture

```mermaid
graph LR
    UI[Razor pages<br/>Home: todo list] --> UoW[UnitOfWork]
    UoW --> Repo[GenericRepository&lt;T&gt;]
    Repo --> DB[(SQLite: TodoApp.db)]
```

## Getting started

Prerequisites: .NET 8 SDK with the .NET MAUI workload (`dotnet workload install maui`).

```bash
git clone https://github.com/mmrzjavv/maui-blazor-todo-app.git
cd maui-blazor-todo-app
dotnet build TodoApp/TodoApp.sln
```

Run on a target platform, for example Windows or Android:

```bash
dotnet build TodoApp/TodoApp.csproj -t:Run -f net8.0-windows10.0.19041.0
dotnet build TodoApp/TodoApp.csproj -t:Run -f net8.0-android
```

## Project structure

```text
Services/
├── Entities/        Todo and Category
├── Repository/      generic repository
└── UnitOfWork/      unit of work over SQLite
TodoApp/
├── Components/      Razor pages and layout
├── Platforms/       Android, iOS, Mac Catalyst, Windows, Tizen hosts
└── MauiProgram.cs   app setup and SQLite path
```

> The Counter and Weather pages come from the default MAUI Blazor template.
