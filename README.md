# School Management System

A full-stack school management application with .NET Web API backend and Angular frontend.

## Prerequisites

- .NET 10.0 SDK
- Node.js (LTS version)
- SQL Server LocalDB

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd erp
```

### 2. Install .NET dependencies

```bash
dotnet restore
```

### 3. Install Angular dependencies

```bash
cd SchoolAppClient.NG
npm install
cd ..
```

## Database Setup

### Create the database

The database will be created automatically when you first run the API. However, if you need to set it up manually:

```bash
dotnet ef database update --project SchoolApp.DAL
```

### Add a new migration

If you make changes to the data models:

```bash
dotnet ef migrations add <MigrationName> --project SchoolApp.DAL
dotnet ef database update --project SchoolApp.DAL
```

### Rollback migration

```bash
dotnet ef database update <PreviousMigration> --project SchoolApp.DAL
```

## Running the Application

### Option 1: Run both services (recommended)

Open two terminal windows:

**Terminal 1 - Backend API:**
```bash
dotnet run --project SchoolApiService
```

**Terminal 2 - Angular Client:**
```bash
cd SchoolAppClient.NG
npm start
```

### Option 2: Using npm start (root)

From the root directory:

```bash
npm start
```

This runs both services in parallel.

## Access the Application

- **API**: http://localhost:5257
- **Angular Client**: http://127.0.0.1:4200

## Default Login

Register a new user or use the credentials:

- **Email**: admin@gmail.com
- **Password**: 12345678

## Project Structure

```
erp/
├── SchoolApiService/          # ASP.NET Core Web API
├── SchoolAppClient.NG/        # Angular 17 frontend
├── SchoolApp.DAL/            # Entity Framework Core data access
├── SchoolApp.Models/         # Shared data models
├── package.json              # Root package.json to run both services
└── README.md
```

## Troubleshooting

### Database connection issues

If you get database connection errors, verify SQL Server LocalDB is running:

```bash
sqlcmd -S "(localdb)\mssqllocaldb" -Q "SELECT @@VERSION"
```

### Port already in use

If ports 5257 or 4200 are in use, modify the ports in:
- `SchoolApiService/Properties/launchSettings.json`
- `SchoolAppClient.NG/package.json`
