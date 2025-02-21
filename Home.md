# User Management System Setup

## Technology Stack
- **Frontend**: React (Vite)
- **Backend**: Django + Django REST Framework
- **Database**: Azure MySQL
- **Authentication**: Office365 (planned) + Traditional Login

## Project Structure
```
backend/
├── api/
│   ├── models.py (Custom User model)
│   ├── views.py (User management endpoints)
│   ├── urls.py (API routing)
│   └── serializers.py (User data serialization)
├── config/
│   ├── settings.py
│   └── urls.py
├── manage.py
├── requirements.txt
└── .env

frontend/
└── (React Vite app structure)
```

### Key Features Implemented
1. **Custom User Model**
   - Fields: username, email, role, status, password, first_name, last_name
   - Default role: "basicuser"
   - Status tracking (active/inactive)

2. **API Endpoints**
   - User Registration: `POST /api/users/`
   - User Login: `POST /api/login/`
   - User Management (Admin only):
     - List Users: `GET /api/users/`
     - Get User: `GET /api/users/<id>/`
     - Update User: `PUT /api/users/<id>/`
     - Delete User: `DELETE /api/users/<id>/`

3. **Authentication**
   - Admin permissions for user management
   - Support for Office365 authentication
