# Complete Tech Stack Guide - Todo Application

## 🏗️ Architecture Overview

This is a **Todo Management Application** built using **ASP.NET Core MVC** with a hybrid architecture that combines:
- **MVC Pattern** (Model-View-Controller) for web UI
- **RESTful API** endpoints for data operations
- **Repository Pattern** for data access abstraction
- **Dependency Injection** for loose coupling

---

## 📦 Core Technologies & Their Purposes

### 1. **.NET 7.0** (Target Framework)
**Purpose:** The runtime and framework version
- Provides the base platform for running C# applications
- Includes modern C# features and performance improvements
- Enables cross-platform development

**Location:** `Todo.csproj` - `<TargetFramework>net7.0</TargetFramework>`

---

### 2. **ASP.NET Core MVC** (Web Framework)
**Purpose:** Main web application framework
- Handles HTTP requests/responses
- Implements MVC pattern (separation of concerns)
- Provides routing, model binding, and view rendering
- Manages application lifecycle

**Key Components:**
- **Controllers** (`Controllers/` folder): Handle user requests
  - `HomeController.cs`: Manages web UI (Login, Signup, Views)
  - `TodoController.cs`: Provides REST API endpoints
- **Views** (`Views/` folder): Razor views for HTML rendering
- **Models** (`Models/` folder): Data structures

**Location:** `Program.cs` - `builder.Services.AddControllersWithViews()`

---

### 3. **Entity Framework Core 7.0** (ORM - Object-Relational Mapping)
**Purpose:** Database abstraction layer
- Maps C# classes to database tables
- Handles database operations (CRUD) without writing SQL
- Manages database connections and transactions
- Provides LINQ queries

**Packages Used:**
- `Microsoft.EntityFrameworkCore` (Core EF)
- `Microsoft.EntityFrameworkCore.InMemory` (In-memory database for development)
- `Microsoft.EntityFrameworkCore.SqlServer` (SQL Server support)
- `Microsoft.EntityFrameworkCore.Design` (Migrations and design-time tools)

**Key Files:**
- `AppDbContext.cs`: Database context (defines database structure)
- `TodoRepo.cs`: Repository using EF Core for data operations

**Location:** `Program.cs` - `builder.Services.AddDbContext<AppDbContext>()`

---

### 4. **ASP.NET Core Identity** (Authentication & Authorization)
**Purpose:** User management and security
- Handles user registration, login, logout
- Manages passwords (hashing, validation)
- Provides role-based authorization
- Cookie-based authentication

**Packages:**
- `Microsoft.AspNetCore.Identity.EntityFrameworkCore` (Identity with EF Core)

**Key Features:**
- User authentication via cookies
- Password requirements configuration
- User roles (Admin, etc.)
- Claims-based identity

**Location:** `Program.cs` - `builder.Services.AddIdentity<ApplicationUser, IdentityRole>()`

**Model:** `ApplicationUser.cs` extends `IdentityUser` with custom fields (FirstName, LastName)

---

### 5. **AutoMapper** (Object-to-Object Mapping)
**Purpose:** Maps between different object types
- Converts `TodoItem` (Model) ↔ `TodoItemReadDto` / `TodoItemCreateDto` (DTOs)
- Reduces boilerplate code
- Separates internal models from API contracts

**Package:** `AutoMapper.Extensions.Microsoft.DependencyInjection`

**Key File:** `Profiles/TodoProfile.cs` - Defines mapping rules

**Example:**
```csharp
// Instead of manually mapping:
var dto = new TodoItemReadDto { Id = item.Id, Title = item.Title, ... };

// AutoMapper does it automatically:
var dto = _mapper.Map<TodoItemReadDto>(item);
```

**Location:** `Program.cs` - `builder.Services.AddAutoMapper()`

---

### 6. **Cookie Authentication**
**Purpose:** Session management for logged-in users
- Stores authentication state in browser cookies
- Automatically validates user on each request
- Handles login/logout

**Package:** `Microsoft.AspNetCore.Authentication`

**Configuration:**
- Login path: `/Account/Login`
- Access denied path: `/Account/AccessDenied`
- Cookie-based scheme

**Location:** `Program.cs` - `builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)`

---

### 7. **Razor Pages / CSHTML** (View Engine)
**Purpose:** Server-side HTML generation
- Combines C# code with HTML
- Dynamic content rendering
- Strongly-typed views with models
- Partial views for reusable components

**Key Features:**
- `@model` directive for type safety
- `@Html` helpers for form generation
- `@RenderPartial` for component reuse
- Anti-forgery tokens for security

**Location:** `Views/` folder - All `.cshtml` files

**Example:** `Views/Home/Index.cshtml` renders the todo list UI

---

### 8. **Bootstrap 4.3.1** (CSS Framework)
**Purpose:** Frontend styling and responsive design
- Pre-built CSS classes for layout
- Responsive grid system
- UI components (modals, buttons, forms, navbar)
- Mobile-friendly design

**Location:** `Views/Shared/_Layout.cshtml` - CDN links

---

### 9. **jQuery** (JavaScript Library)
**Purpose:** DOM manipulation and AJAX
- Simplifies JavaScript code
- Handles form submissions
- DOM event handling

**Location:** `Views/Shared/_Layout.cshtml` - CDN link

---

### 10. **Docker** (Containerization)
**Purpose:** Deployment and environment consistency
- Packages application with dependencies
- Ensures same environment (dev/prod)
- Easy deployment to cloud (GCP in this case)

**Key File:** `Dockerfile`
- Multi-stage build (build + runtime)
- Uses .NET 7.0 SDK for building
- Uses .NET 7.0 runtime for execution

**Deployment:** Used for production on Google Cloud Platform

---

### 11. **Newtonsoft.Json** (JSON Serialization)
**Purpose:** JSON data handling
- Serializes/deserializes objects to/from JSON
- Used in HTTP client for API communication
- Handles complex object graphs

**Package:** `Newtonsoft.Json`

**Location:** `HttpTodoDataClient.cs` - Serializes DTOs for API calls

---

### 12. **HTTP Client** (API Communication)
**Purpose:** Inter-service communication
- Makes HTTP requests to REST APIs
- Used for syncing data between services
- Handles async operations

**Key File:** `SyncDataServices/Http/HttpTodoDataClient.cs`
- Sends todo items from web layer to API layer
- Uses `HttpClient` for POST requests

**Location:** `Program.cs` - `builder.Services.AddHttpClient<ITodoDataClient, HttpTodoDataClient>()`

---

## 🏛️ Architecture Patterns

### **1. MVC Pattern (Model-View-Controller)**
```
User Request → Controller → Model/Repository → Database
                ↓
              View (HTML) → User
```

- **Model:** `TodoItem`, `ApplicationUser` - Data structures
- **View:** `.cshtml` files - UI presentation
- **Controller:** `HomeController`, `TodoController` - Request handling

---

### **2. Repository Pattern**
**Purpose:** Abstracts data access logic

**Interface:** `ITodoRepo.cs` - Defines contract
**Implementation:** `TodoRepo.cs` - EF Core implementation

**Benefits:**
- Easy to swap data sources (SQL Server → In-Memory → MongoDB)
- Testable (can mock repository)
- Centralized data access logic

---

### **3. DTO Pattern (Data Transfer Objects)**
**Purpose:** Separate internal models from API contracts

**DTOs:**
- `TodoItemCreateDto` - For creating todos (no Id)
- `TodoItemReadDto` - For reading todos (includes Id)

**Benefits:**
- API versioning
- Security (hide internal fields)
- Different validation rules

---

### **4. Dependency Injection**
**Purpose:** Loose coupling and testability

**Services Registered in `Program.cs`:**
- `ITodoRepo` → `TodoRepo`
- `ITodoDataClient` → `HttpTodoDataClient`
- `AppDbContext` (EF Core)
- `UserManager<ApplicationUser>`
- `SignInManager<ApplicationUser>`
- `IMapper` (AutoMapper)

**Benefits:**
- Easy to test (inject mocks)
- Flexible (swap implementations)
- Automatic lifecycle management

---

## 📁 Project Structure

```
Todo/
├── Controllers/          # Request handlers
│   ├── HomeController.cs    # Web UI (Login, Views)
│   └── TodoController.cs    # REST API endpoints
│
├── Models/              # Data structures
│   ├── TodoItem.cs          # Todo entity
│   └── ApplicationUser.cs    # User entity
│
├── Views/               # UI templates (Razor)
│   ├── Home/               # Home views
│   └── Shared/             # Layout, partials
│
├── Data/                # Data access layer
│   ├── AppDbContext.cs     # Database context
│   ├── ITodoRepo.cs        # Repository interface
│   └── TodoRepo.cs         # Repository implementation
│
├── Dtos/                # Data Transfer Objects
│   ├── TodoItemCreateDto.cs
│   └── TodoItemReadDto.cs
│
├── Profiles/            # AutoMapper configurations
│   └── TodoProfile.cs
│
├── Enums/               # Enumerations
│   ├── StatusType.cs       # OPEN, ARCHIVED, COMPLETED
│   └── PriorityType.cs     # HIGH, LOW
│
├── SyncDataServices/    # External service communication
│   └── Http/
│       └── HttpTodoDataClient.cs
│
├── Data/
│   └── PrepDb.cs        # Database seeding (initial data)
│
├── Program.cs           # Application entry point & configuration
├── Todo.csproj          # Project file (dependencies)
└── Dockerfile           # Container configuration
```

---

## 🔄 Request Flow Examples

### **1. User Login Flow**
```
1. User visits /Home/Login
2. HomeController.Login() returns Login view
3. User submits credentials
4. HomeController.Login(LoginViewModel) validates
5. UserManager checks password
6. Claims created → Cookie authentication
7. Redirect to /Home/Index?userId=xxx
```

### **2. Create Todo Item Flow**
```
1. User clicks "+" button → Modal opens
2. User fills form → Submits
3. HomeController.Create() receives TodoItemCreateDto
4. HttpTodoDataClient sends POST to API
5. TodoController.CreateNewTodoItem() receives request
6. AutoMapper converts DTO → TodoItem
7. TodoRepo.CreateTodoItem() saves to database
8. Redirect to Index view
```

### **3. View Todos Flow**
```
1. User visits /Home/Index?userId=xxx
2. HomeController.Index() calls _dbContext.TodoItems
3. Filters by userId and status
4. Passes to View
5. Razor view renders HTML with Bootstrap
6. Browser displays todo list
```

---

## 🗄️ Database

### **In-Memory Database (Development)**
- **Type:** `UseInMemoryDatabase("InMem")`
- **Purpose:** Fast development, no setup required
- **Note:** Data is lost on restart

### **SQL Server (Production Ready)**
- **Package:** `Microsoft.EntityFrameworkCore.SqlServer`
- **Can be configured** in `appsettings.json` or `appsettings.Production.json`

### **Database Schema:**
- **TodoItems Table:**
  - Id (int, PK)
  - Title (string, required)
  - Description (string, nullable)
  - UserId (string, required)
  - Status (StatusType enum)
  - Date (DateOnly, nullable)
  - Priority (PriorityType enum, nullable)

- **Users Table:** (via Identity)
  - Id, UserName, Email, PasswordHash, etc.
  - FirstName, LastName (custom fields)

### **Data Seeding:**
**File:** `Data/PrepDb.cs`

**Purpose:** Initializes database with sample data on startup

**What it seeds:**
1. **Roles:** "Admin" and "User" roles
2. **Users:**
   - `admin` / `AdminPassword123!` (Admin role)
   - `user` / `UserPassword123!` (User role)
3. **Sample Todos:** 3 sample todo items for testing

**Called from:** `Program.cs` - `PrepDb.PrepPopulation(app, false)`

**Note:** Only seeds if database is empty (prevents duplicates)

---

## 🔐 Security Features

1. **Cookie Authentication:** Secure session management
2. **Anti-Forgery Tokens:** Prevents CSRF attacks (`@Html.AntiForgeryToken()`)
3. **Password Hashing:** Identity handles password security
4. **User Isolation:** Todos filtered by UserId
5. **HTTPS Redirection:** Enforced in production

---

## 🚀 Deployment

**Production Setup (GCP):**
1. Build Docker image: `docker build -t todo .`
2. Run container: `docker run -d -p 80:80 todo`
3. Access: `http://35.211.34.128/`

**Dockerfile Strategy:**
- Multi-stage build (smaller final image)
- Build stage: Compiles application
- Runtime stage: Only includes runtime (no SDK)

---

## 📊 Summary: Tech Stack by Purpose

| Purpose | Technology |
|---------|-----------|
| **Backend Framework** | ASP.NET Core MVC 7.0 |
| **Database ORM** | Entity Framework Core 7.0 |
| **Database** | In-Memory (dev) / SQL Server (prod) |
| **Authentication** | ASP.NET Core Identity + Cookie Auth |
| **Object Mapping** | AutoMapper |
| **View Engine** | Razor (CSHTML) |
| **Frontend Styling** | Bootstrap 4.3.1 |
| **JavaScript** | jQuery |
| **JSON Handling** | Newtonsoft.Json |
| **HTTP Client** | HttpClient |
| **Containerization** | Docker |
| **Language** | C# (.NET 7.0) |

---

## 🎯 Key Design Decisions

1. **Hybrid Architecture:** MVC for UI + API Controller for REST endpoints
2. **Repository Pattern:** Easy to test and swap data sources
3. **DTOs:** Clean API contracts, separation of concerns
4. **In-Memory DB:** Fast development, easy to switch to real DB
5. **Cookie Auth:** Simple, no JWT complexity for this use case
6. **AutoMapper:** Reduces mapping boilerplate
7. **Docker:** Consistent deployment across environments

---

This architecture provides a **scalable, maintainable, and testable** todo application with modern .NET practices! 🎉

