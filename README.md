#  Hotel Booking Backend (ASP.NET Core Web API)

This repository contains the **backend service** for the Hotel Booking & Reservation System.  
Built with **ASP.NET Core** and **SQL Server**, it exposes REST APIs for user authentication, hotel/room management, bookings, and payments.

---

##  Features
-  User Authentication & JWT
-  Role-based access (Admin / User)
-  CRUD for Hotels & Rooms (Admin only)
-  Create/View Bookings (Users/Admin)
-  Payment endpoint (mock/dummy; extendable)
-  API documentation via Swagger

---

##  Tech Stack
- **Framework:** ASP.NET Core (7.0+)
- **Language:** C#
- **Database:** SQL Server (Entity Framework Core)
- **Authentication:** JWT Bearer Tokens
- **Docs:** Swagger UI

---

##  Quick Start

### Prerequisites
- [.NET SDK 7.0+](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB / SQL Server / Azure SQL)
- (Optional) EF Core CLI:  
  ```bash
  dotnet tool install --global dotnet-ef

### 2) Clone the repo
```bash
git clone https://github.com/Vasimbasha630/HotelBookingBackend.git
cd HotelBookingBackend

### 3) Restore dependencies


dotnet restore


"ConnectionStrings": {
  "DefaultConnection": "Server=VASIMBASHA\SQLEXPRESS;Database=HotelBookingDB;Trusted_Connection=True;Encrypt=False;"
}
4) Restore dependencies
dotnet restore

5) Apply migrations
dotnet ef database update

6) Run the API
dotnet run

📡 API Endpoints
Authentication

POST /api/auth/register — register new user

POST /api/auth/login — login & receive JWT

Hotels

GET /api/hotels

GET /api/hotels/{id}

POST /api/hotels (Admin)

PUT /api/hotels/{id} (Admin)

DELETE /api/hotels/{id} (Admin)

Rooms

GET /api/rooms

GET /api/rooms/{id}

POST /api/rooms (Admin)

PUT /api/rooms/{id} (Admin)

DELETE /api/rooms/{id} (Admin)

Bookings

POST /api/bookings — create booking (User)

GET /api/bookings/user — bookings for logged-in user

GET /api/bookings — all bookings (Admin)

Payments

POST /api/payments — mock payment endpoint
