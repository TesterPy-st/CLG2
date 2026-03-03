# Nalanda Institute  
## 🏗 1️⃣ High-Level Architecture  
```bash
User (Browser)
     ↓
Frontend (Next.js - Vercel)
     ↓ API Calls (JWT)
Backend (Node + Express - Render)
     ↓
MongoDB Atlas
```


## 🎓 2️⃣ System Modules   
### 🌐 Public Website  
* Home
* About College
* Departments
* Faculty List
* Admission Info
* Gallery
* Notices
* Contact Page

### 🔐 Admin Panel  
* Dashboard
* Manage Faculty
* Manage Students
* Manage Courses
* Manage Departments
* Admission Applications
* Fee Records
* Results Upload
* Attendance Management
* Gallery Upload  

### 👨‍🏫 Faculty Panel  
* Login
* Mark Attendance
* Upload Results
* View Student List
* Update Profile  


## 📁 3️⃣ Complete File Structure  
### 🔹 Frontend (Next.js) 
```bash
college-frontend/
│
├── app/
│   ├── page.tsx                 → Home
│   ├── about/page.tsx
│   ├── departments/page.tsx
│   ├── faculty/page.tsx
│   ├── admission/page.tsx
│   ├── gallery/page.tsx
│   ├── contact/page.tsx
│
│   ├── login/page.tsx
│
│   ├── admin/
│   │     ├── dashboard/page.tsx
│   │     ├── faculty/page.tsx
│   │     ├── students/page.tsx
│   │     ├── admissions/page.tsx
│   │     ├── fees/page.tsx
│   │     ├── results/page.tsx
│   │     ├── attendance/page.tsx
│
│   ├── faculty-panel/
│   │     ├── dashboard/page.tsx
│   │     ├── attendance/page.tsx
│   │     ├── results/page.tsx
│
├── components/
│   ├── Navbar.tsx
│   ├── Footer.tsx
│   ├── ProtectedRoute.tsx
│   ├── RoleGuard.tsx
│
├── lib/
│   ├── api.ts
│   ├── auth.ts
│
├── middleware.ts           → JWT protection
├── tailwind.config.js
└── package.json
```

### 🔹 Backend (Node + Express)  
```bash
college-backend/
│
├── src/
│   ├── controllers/
│   │     ├── auth.controller.js
│   │     ├── faculty.controller.js
│   │     ├── student.controller.js
│   │     ├── admission.controller.js
│   │     ├── fee.controller.js
│   │     ├── result.controller.js
│   │     ├── attendance.controller.js
│   │     ├── gallery.controller.js
│
│   ├── models/
│   │     ├── User.js
│   │     ├── Faculty.js
│   │     ├── Student.js
│   │     ├── Department.js
│   │     ├── Course.js
│   │     ├── Admission.js
│   │     ├── Fee.js
│   │     ├── Result.js
│   │     ├── Attendance.js
│   │     ├── Gallery.js
│
│   ├── routes/
│   │     ├── auth.routes.js
│   │     ├── faculty.routes.js
│   │     ├── student.routes.js
│   │     ├── admission.routes.js
│   │     ├── fee.routes.js
│   │     ├── result.routes.js
│   │     ├── attendance.routes.js
│   │     ├── gallery.routes.js
│   │     └── index.js
│
│   ├── middleware/
│   │     ├── auth.middleware.js
│   │     ├── role.middleware.js
│   │     ├── error.middleware.js
│
│   ├── utils/
│   │     ├── jwt.js
│   │     ├── pdfGenerator.js
│   │
│   ├── config/
│   │     ├── db.js
│   │     ├── env.js
│
│   ├── app.js
│   └── server.js
│
├── uploads/          ← gallery images
├── .env
└── package.json
```

## 🗄 4️⃣ MongoDB Schema Design
### 🧑 User (For Login)
```bash
{
  name: String,
  email: String,
  password: String (hashed),
  role: "admin" | "faculty",
  createdAt: Date
}
```

### 🎓 Student
```bash
{
  name,
  rollNumber,
  departmentId,
  year,
  admissionDate
}
```
### 📚 Course
```bash
{
  name,
  code,
  departmentId,
  semester
}
```
### 📝 Result
```bash
{
  studentId,
  courseId,
  marks,
  grade,
  publishedBy,
  semester,
  year
}
```
### 📆 Attendance
```bash
{
  studentId,
  courseId,
  date,
  status: "present" | "absent",
  markedBy
}
```
### 💰 Fee
```bash
{
  studentId,
  amount,
  status: "paid" | "unpaid",
  semester,
  dueDate
}
```
### 🖼 Gallery
```bash
{
  title,
  imageUrl,
  uploadedBy,
  createdAt
}
```

## 🔐 5️⃣ Authentication Flow
1. Admin/Faculty logs in
2. Backend verifies password
3. JWT token generated
4. Token stored in HTTP-only cookie
5. Middleware checks:
     * Is token valid?
     * Does role match route?

## 🛡 6️⃣ Role-Based Access Matrix
 ```bash
 | Module          | Admin  | Faculty |  
| --------------- | -----  | ------- |  
| Manage Faculty  | ✅    | ❌      |  
| Manage Students | ✅    | ❌      |  
| Attendance      | ✅    | ✅      |  
| Publish Results | ✅    | ✅      |  
| Fee Records     | ✅    | ❌      |  
| Gallery Upload  | ✅    | ❌      |  

```  
## 📄 7️⃣ PDF Result Download
#### Backend:
* Fetch student result
* Generate PDF
* Return downloadable file

### Frontend:
* "Download Result" button
* API call → triggers PDF download

## ☁ 8️⃣ Deployment Plan
### Frontend
* Deploy on Vercel
* Environment variable:
```bash
NEXT_PUBLIC_API_URL
```

### Backend
* Deploy on Render
* Connect to MongoDB Atlas

## 🔒 9️⃣ Security Hard
* Password hashing (bcrypt)
* JWT expiry
* Rate limiting
* Helmet middleware
* Input validation
* File upload validation (image only)

## 🚀 1️⃣0️⃣ Future Expansion
* SMS notifications
* Payment gateway
* AI chatbot
* Mobile app
* Analytics dashboard


## 🏆 Final Result  
 ✔  Modern UI  
 ✔  Faculty/Admin portal  
 ✔  Admission management  
 ✔  Attendance system  
 ✔  Result publishing + PDF  
 ✔  Fee management  
 ✔  Gallery upload  
 ✔  Role-based secure system  
 ✔  Cloud deployment  
