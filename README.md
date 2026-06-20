# ✈️ AirplaneSystem API

**International Airline Ticketing System REST API**

---

## 🌐 Base URL

```
https://your-domain.com/api/v1
```

---

## 🔑 Authentication

This API uses **JWT Bearer Token** authentication.

**Header:**
```
Authorization: Bearer {your_access_token}
```

**Public endpoints** (no token required):
- `/auth/login`
- `/auth/register`
- `/auth/forgot-password`
- `/auth/reset-password`
- `/auth/verify-email`

---

## 📋 API Endpoints

### 🔐 Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register new user |
| POST | `/auth/login` | Login & get tokens |
| POST | `/auth/refresh-token` | Refresh access token |
| POST | `/auth/revoke-token` | Revoke token |
| POST | `/auth/verify-email` | Verify email |
| POST | `/auth/forgot-password` | Request password reset |
| POST | `/auth/reset-password` | Reset password |
| GET | `/auth/me` | Get current user info |

---

### ✈️ Flights
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/flights` | List all flights (paginated) |
| POST | `/flights` | Create flight (Admin) |
| GET | `/flights/{id}` | Get flight by ID |
| PUT | `/flights/{id}` | Update flight (Admin) |
| DELETE | `/flights/{id}` | Delete flight (Admin) |
| GET | `/flights/{id}/seats` | Get seat map |
| PATCH | `/flights/{id}/status` | Update flight status |

---

### 🔍 Search
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/search/one-way` | Search one-way flights |
| POST | `/search/round-trip` | Search round-trip flights |
| POST | `/search/multi-city` | Search multi-city flights |

---

### 📅 Bookings
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/bookings` | Create booking |
| GET | `/bookings` | Get user bookings |
| GET | `/bookings/{id}` | Get booking by ID |
| GET | `/bookings/reference/{reference}` | Get booking by reference |
| PATCH | `/bookings/{id}/cancel` | Cancel booking |
| POST | `/bookings/{id}/select-seat` | Select seat |
| GET | `/bookings/admin` | Get all bookings (Admin) |

---

### 💳 Payments
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/payments/intent` | Create payment intent |
| POST | `/payments/confirm` | Confirm payment |
| POST | `/payments/promo/validate` | Validate promo code |
| POST | `/payments/refund` | Request refund |
| GET | `/payments/{id}` | Get payment details |
| GET | `/payments/admin` | Get all payments (Admin) |
| PATCH | `/payments/refund/{id}/process` | Process refund (Admin) |
| POST | `/payments/webhook` | Stripe webhook |

---

### 🎫 Tickets
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tickets/booking/{bookingId}` | Get tickets by booking |
| GET | `/tickets/{ticketNumber}` | Get ticket details |
| GET | `/tickets/{ticketNumber}/download` | Download ticket (PDF) |
| GET | `/tickets/{ticketNumber}/boarding-pass` | Download boarding pass |
| POST | `/tickets/{ticketNumber}/check-in` | Check-in passenger |

---

### 👤 Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/profile` | Get user profile |
| PUT | `/users/profile` | Update profile |
| PUT | `/users/passport` | Update passport info |
| GET | `/users` | List users (Admin) |
| GET | `/users/{id}` | Get user by ID (Admin) |
| DELETE | `/users/{id}` | Delete user (Admin) |
| PATCH | `/users/{id}/activate` | Activate/deactivate user (Admin) |

---

### 🏢 Airlines
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/airlines` | List airlines |
| POST | `/airlines` | Create airline (Admin) |
| GET | `/airlines/{id}` | Get airline |
| PUT | `/airlines/{id}` | Update airline (Admin) |

---

### 🛫 Airports
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/airports` | List airports (paginated) |
| POST | `/airports` | Create airport (Admin) |
| GET | `/airports/{iataCode}` | Get airport by IATA code |
| PUT | `/airports/{id}` | Update airport (Admin) |
| DELETE | `/airports/{id}` | Delete airport (Admin) |

---

### 📊 Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/dashboard` | Dashboard stats |
| GET | `/admin/reports/revenue` | Revenue report |
| GET | `/admin/reports/bookings` | Booking report |
| GET | `/admin/audit-logs` | Audit logs (paginated) |
| POST | `/admin/agents` | Create agent |
| POST | `/admin/notifications/flight-alert` | Send flight alert |

---

## 📦 Common Request/Response Examples

### Login
```json
POST /auth/login
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4=",
  "expiresIn": 3600,
  "tokenType": "Bearer",
  "user": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "fullName": "John Doe",
    "email": "user@example.com",
    "role": "Passenger",
    "isEmailVerified": true
  }
}
```

### Search Flights
```json
POST /search/one-way
{
  "originIata": "JFK",
  "destinationIata": "LHR",
  "departureDate": "2026-07-15",
  "passengers": {
    "adults": 2,
    "children": 1,
    "infants": 0
  },
  "seatClass": "Economy",
  "maxStops": 1
}
```

### Create Booking
```json
POST /bookings
{
  "tripType": "OneWay",
  "segments": [
    {
      "flightId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "seatClass": "Economy"
    }
  ],
  "passengers": [
    {
      "firstName": "John",
      "lastName": "Doe",
      "passengerType": "Adult",
      "dateOfBirth": "1990-01-01",
      "passportNumber": "AB123456",
      "passportExpiry": "2030-01-01",
      "passportCountry": "US"
    }
  ],
  "promoCode": "SAVE20"
}
```

---

## 🧩 Common Enums

| Enum | Values |
|------|--------|
| **BookingStatus** | `PendingPayment`, `Confirmed`, `Cancelled`, `Expired`, `Refunded` |
| **FlightStatus** | `Scheduled`, `Delayed`, `Cancelled`, `Boarding`, `Departed`, `Arrived` |
| **SeatClass** | `Economy`, `Business`, `First` |
| **TripType** | `OneWay`, `RoundTrip`, `MultiCity` |
| **PassengerType** | `Adult`, `Child`, `Infant` |
| **PaymentStatus** | `Pending`, `Succeeded`, `Failed`, `Cancelled`, `Refunded` |
| **UserRole** | `Passenger`, `Agent`, `Admin` |

---

## 📄 Error Responses

All error responses follow the **Problem Details** format (RFC 7807):

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Bad Request",
  "status": 400,
  "detail": "Invalid email format",
  "instance": "/api/v1/auth/register"
}
```

**Common HTTP Status Codes:**
| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |

---

## 🛠️ Development & Testing

### Import to Postman
1. Save the OpenAPI spec as `openapi.json`
2. Import into Postman: `File → Import`
3. Set environment variable `{{baseUrl}}` to your API URL

### Test with cURL
```bash
# Login
curl -X POST https://your-domain.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"securepassword"}'

# Get flights (authenticated)
curl -X GET https://your-domain.com/api/v1/flights \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

---

## 👨‍💻 Contact

**Developer:** Mauf Hasan  
📧 Email: marufhasanash@gmail.com

---

## 📝 License

Proprietary — for internal use with the AirplaneSystem platform only.

---
