
# 2026-RequiRoom-docs

## Project Overview
RequiRoom is a web-based system that allows users to reserve rooms and enables administrators to manage room availability and approve reservation requests.

The system is built using:
- **ASP.NET Framework (Backend API)**
- **React + TypeScript (Frontend)**
- **JWT Authentication**
- **Role-Based Authorization (User & Admin)**

---

## System Architecture

The application follows a layered architecture:

- **Models** → Represent core domain entities (User, Room, Reservation)
- **Controllers** → Handle API requests and business logic
- **DTOs** → Manage request/response data contracts
- **JWT Authentication** → Secure API endpoints
- **Frontend (React)** → User interface consuming backend APIs

---

## Core Features

### Authentication & Authorization
- JWT-based authentication
- Role-based access control:
  - `User`
  - `Admin`
- Secure protected endpoints

### User Management
- Register new users
- Login with JWT token generation
- Delete user (Admin-controlled if implemented)

### Room Management
- Create room (Admin)
- View all rooms
- Update room information (Admin)
- Delete room (Admin)

### Reservation Management
- Create reservation ticket (User)
- View reservation(s)
- Approve / Reject reservation (Admin)
- Prevent overlapping reservations
- Reservation status:
  - Pending
  - Approved
  - Rejected

---

## Project Structure
### Backend
|/backend|  |  |
|--|--|--|
|  | /Controllers|
|  | /Models
|  |  | /DTOs
|  | /Services

### Frontend
|/frontend|  | |  |
|--|--|--|--|
|  | /scr|
|  |  | /assets
|  |  | /pages
|  |  |  | /admin
|  |  | /services

## API Endpoints
> Fill this later

