I'll add frontend documentation to your markdown file:

```markdown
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
├── src/
│   ├── components/
│   │   ├── UserTable.jsx (User list and management)
│   │   ├── UserForm.jsx (Create/Edit user form)
│   │   └── Login.jsx (Authentication form)
│   ├── services/
│   │   └── api.js (API configuration and endpoints)
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── vite.config.js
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

4. **Frontend Components**
   - **Login Page**
     - Traditional username/password authentication
     - Role-based redirection
     - Error handling for invalid credentials
   
   - **User Table**
     - Material-UI DataGrid for user listing
     - Pagination support
     - Inline actions (Edit/Delete)
     - Role-based access control
     - Real-time status updates
   
   - **User Form**
     - Create/Edit user functionality
     - Form validation
     - Role selection (admin/user)
     - Status management (active/deactivated)
     - Password management (required for new users, optional for updates)