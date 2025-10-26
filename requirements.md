# Airbnb Backend Requirements

## 1. User Authentication
### Functional Requirements
- Register, login, and logout
- Passwords hashed using bcrypt
- JWT tokens for authentication

### API Endpoints
- POST /api/v1/register
- POST /api/v1/login
- GET /api/v1/profile

### Validation
- Email format validation
- Password length ≥ 8 characters

---

## 2. Property Management
### Functional Requirements
- Hosts can add, update, and delete properties
- Guests can view available properties

### API Endpoints
- POST /api/v1/properties
- GET /api/v1/properties/:id

### Data Model
- id, title, description, location, price, host_id

---

## 3. Booking System
### Functional Requirements
- Guests can book and cancel reservations
- Prevent double booking for same dates

### API Endpoints
- POST /api/v1/bookings
- GET /api/v1/bookings/:id

### Performance Criteria
- Responses < 500ms under normal load
