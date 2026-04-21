# 🔗 API Documentation

Base URL:
/api/v1/
Reports
POST /reports
GET /reports
GET /reports/:id
POST /reports/:id/vote
Users
POST /users/signup
POST /users/signin
Routes
POST /routes/estimate
GET /routes
Alerts
POST /alerts/subscriptions
GET /alerts


---

# 🔐 5. Authentication & Security

## ✍️ حطي:
```md
# 🔐 Authentication & Security

The system uses JWT authentication:

- Access Token
- Refresh Token

## Features
- Role-based access (admin, moderator, user)
- Password hashing (bcrypt)
- Token expiration
- Input validation