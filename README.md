# School Management API

A comprehensive RESTful API for managing school operations including students, classes, subjects, grades, and teacher assignments.

## 🚀 Features

- **Student Management**: CRUD operations for student records
- **Class Management**: Manage class information and assignments
- **Subject Management**: Handle academic subjects
- **Grade Management**: Track student grades and performance
- **Teacher Assignment Management**: Assign teachers to classes and subjects
- **Authentication & Authorization**: JWT-based security
- **Attendance Tracking**: Monitor student attendance

## 🛠 Technology Stack

- **Framework**: ASP.NET Core 8.0
- **Database**: SQL Server with Entity Framework Core
- **Authentication**: JWT Bearer tokens with ASP.NET Core Identity
- **API Documentation**: Swagger/OpenAPI
- **Architecture**: Repository and Service pattern

## 📋 Prerequisites

Before running this application, make sure you have:

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) installed
- SQL Server or SQL Server LocalDB
- Visual Studio 2022 or VS Code (optional)

## 🔧 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd SchoolManagementAPI-master
   ```

2. **Navigate to the project directory**
   ```bash
   cd SchoolManagementAPI
   ```

3. **Restore NuGet packages**
   ```bash
   dotnet restore
   ```

4. **Update database connection string** (if needed)
   - Open `appsettings.json`
   - Modify the `DefaultConnection` string if using a different SQL Server instance

5. **Create and migrate the database**
   ```bash
   dotnet ef database update
   ```

6. **Run the application**
   ```bash
   dotnet run
   ```

## 🌐 API Endpoints

The API will be available at:
- **HTTPS**: `https://localhost:7203`
- **HTTP**: `http://localhost:5203`
- **Swagger UI**: `https://localhost:7203/swagger`

### Authentication Endpoints
- `POST /api/Auth/Register` - Register new user
- `POST /api/Auth/Login` - User login

### Student Endpoints
- `GET /api/Students/GetAllStudents` - Get all students
- `GET /api/Students/GetStudentById/{id}` - Get student by ID
- `POST /api/Students/CreateStudent` - Create new student
- `PUT /api/Students/UpdateStudent/{id}` - Update student
- `DELETE /api/Students/DeleteStudent/{id}` - Delete student

### Class Endpoints
- `GET /api/Classes/GetAllClasses` - Get all classes
- `GET /api/Classes/GetClassById/{id}` - Get class by ID
- `POST /api/Classes/CreateClass` - Create new class
- `PUT /api/Classes/UpdateClass/{id}` - Update class
- `DELETE /api/Classes/DeleteClass/{id}` - Delete class

### Subject Endpoints
- `GET /api/Subjects/GetAllSubjects` - Get all subjects
- `GET /api/Subjects/GetSubjectById/{id}` - Get subject by ID
- `POST /api/Subjects/CreateSubject` - Create new subject
- `PUT /api/Subjects/UpdateSubject/{id}` - Update subject
- `DELETE /api/Subjects/DeleteSubject/{id}` - Delete subject

### Grade Endpoints
- `GET /api/Grades/GetAllGrades` - Get all grades
- `GET /api/Grades/GetGradeById/{id}` - Get grade by ID
- `POST /api/Grades/CreateGrade` - Create new grade
- `PUT /api/Grades/UpdateGrade/{id}` - Update grade
- `DELETE /api/Grades/DeleteGrade/{id}` - Delete grade

### Teacher Assignment Endpoints
- `GET /api/TeacherAssignments/GetAllTeacherAssignments` - Get all assignments
- `GET /api/TeacherAssignments/GetTeacherAssignmentById/{id}` - Get assignment by ID
- `POST /api/TeacherAssignments/CreateTeacherAssignment` - Create new assignment
- `PUT /api/TeacherAssignments/UpdateTeacherAssignment/{id}` - Update assignment
- `DELETE /api/TeacherAssignments/DeleteTeacherAssignment/{id}` - Delete assignment

## 📊 Database Schema

The application uses the following main entities:

- **Students**: Student personal information and academic details
- **Classes**: Class information with teacher assignments
- **Subjects**: Academic subjects offered
- **Grades**: Student grades for subjects
- **TeacherAssignments**: Teacher-to-class-subject assignments
- **Attendance**: Student attendance records
- **ApplicationUser**: User authentication data

## 🔐 Authentication

The API uses JWT (JSON Web Tokens) for authentication:

1. Register a new user via `/api/Auth/Register`
2. Login with credentials via `/api/Auth/Login`
3. Include the JWT token in the `Authorization` header for protected endpoints:
   ```
   Authorization: Bearer <your-jwt-token>
   ```

## 🧪 Testing with Swagger

1. Run the application
2. Navigate to `https://localhost:7203/swagger`
3. Use the interactive API documentation to test endpoints
4. For protected endpoints, first authenticate and use the "Authorize" button

## 📁 Project Structure

```
SchoolManagementAPI/
├── Controllers/          # API Controllers
├── Models/              # Entity models
├── DTOs/                # Data Transfer Objects
├── Repositories/        # Repository pattern implementation
│   ├── Interfaces/      # Repository interfaces
│   └── Implementations/ # Repository implementations
├── Services/            # Business logic services
│   ├── Interfaces/      # Service interfaces
│   └── Implementations/ # Service implementations
├── Middlewares/         # Custom middlewares
├── Migrations/          # Entity Framework migrations
└── Properties/          # Launch settings
```

## ⚙ Configuration

### Database Configuration
The application uses SQL Server LocalDB by default. To change the database:

1. Update `appsettings.json`:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Your-Connection-String-Here"
     }
   }
   ```

### JWT Configuration
Update JWT settings in `appsettings.json`:
```json
{
  "Jwt": {
    "Key": "Your-Secret-Key-Here",
    "Issuer": "YourIssuer",
    "Audience": "YourAudience"
  }
}
```

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Ensure SQL Server/LocalDB is running
   - Verify connection string in `appsettings.json`
   - Run `dotnet ef database update`

2. **Port Already in Use**
   - Change ports in `Properties/launchSettings.json`
   - Or stop the conflicting process

3. **JWT Token Issues**
   - Ensure JWT key is configured in `appsettings.json`
   - Check token expiration (default: 30 minutes)

## 📝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests (if available)
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions, please contact the development team or create an issue in the repository.

---

**Happy Coding! 🚀**