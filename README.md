# 🏛️ HallMate - Hall Management System

A comprehensive, modern hall booking and management system designed for Centurion University, Vizianagaram. HallMate streamlines the process of discovering, checking availability, and booking campus gallery halls with an intuitive interface and robust administrative controls.

![Next.js](https://img.shields.io/badge/Next.js-14.0-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![MongoDB](https://img.shields.io/badge/MongoDB-8.18-green?style=for-the-badge&logo=mongodb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-38bdf8?style=for-the-badge&logo=tailwind-css)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [API Endpoints](#-api-endpoints)
- [Features Overview](#-features-overview)
- [Contributing](#-contributing)
- [License](#-license)
- [Support](#-support)

## ✨ Features

### 👥 User Features
- **User Authentication**: Secure signup and login with email domain validation (`@cutmap.ac.in`)
- **Hall Discovery**: Browse available halls with detailed descriptions and images
- **Availability Check**: Real-time availability checking with date and time slot selection
- **Booking Management**: Create, view, and manage personal bookings
- **Email Notifications**: Receive email updates on booking status changes
- **Password Recovery**: Secure password reset functionality via email

### 🔐 Admin Features
- **Comprehensive Dashboard**: Centralized control panel with real-time metrics
- **Hall Management**: 
  - Add new halls with specifications
  - Update existing hall details
  - Delete halls from the system
- **Booking Management**:
  - View bookings by individual halls
  - Approve or reject pending bookings
  - View all bookings across all halls
  - Track booking statistics
- **User Management**: View and manage registered users
- **Email Notifications**: Automated email notifications for new bookings

### 🎨 UI/UX Features
- **Modern Design**: Beautiful, responsive interface with gradient themes
- **Real-time Updates**: Dynamic data loading and updates
- **Intuitive Navigation**: Easy-to-use sidebar navigation
- **Status Indicators**: Visual status badges for bookings
- **Mobile Responsive**: Optimized for all device sizes

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework

### Backend
- **Next.js API Routes** - Serverless API endpoints
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **Node.js** - Runtime environment

### Additional Libraries
- **bcryptjs** - Password hashing
- **nodemailer** - Email sending functionality

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.0 or higher
- **npm** or **yarn** package manager
- **MongoDB** database (local or cloud instance like MongoDB Atlas)
- **Gmail Account** (for email functionality)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/hallmate-booking-system.git
   cd hallmate-booking-system
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory:
   ```env
   # MongoDB Configuration
   MONGODB_URI=mongodb://localhost:27017/
   MONGODB_DB=GHM

   # Email Configuration (Gmail)
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-app-password

   # Application URL
   NEXT_PUBLIC_BASE_URL=http://localhost:3000
   ```

   > **Note**: For Gmail, you need to:
   > 1. Enable 2-Step Verification in your Google Account
   > 2. Generate an App Password: [Google App Passwords](https://myaccount.google.com/apppasswords)
   > 3. Use the generated App Password as `EMAIL_PASS`

4. **Start MongoDB**
   
   Make sure MongoDB is running on your system:
   ```bash
   # Windows
   mongod

   # macOS/Linux
   sudo systemctl start mongod
   ```

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

6. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

## ⚙️ Configuration

### MongoDB Setup

#### Local MongoDB
1. Install MongoDB Community Edition
2. Start MongoDB service
3. Update `MONGODB_URI` in `.env.local`:
   ```env
   MONGODB_URI=mongodb://localhost:27017/
   ```

#### MongoDB Atlas (Cloud)
1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update `.env.local`:
   ```env
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/
   ```

### Email Configuration

1. **Gmail Setup**:
   - Go to Google Account Settings
   - Enable 2-Step Verification
   - Generate App Password
   - Use the App Password in `EMAIL_PASS`

2. **Test Email Configuration**:
   ```bash
   # Use the test endpoint
   POST /api/test-email
   Body: { "email": "test@cutmap.ac.in" }
   ```

## 📁 Project Structure

```
hallmate-booking-system/
├── app/
│   ├── admin-dashboard/      # Admin control panel
│   ├── api/                  # API routes
│   │   ├── auth/            # Authentication endpoints
│   │   ├── bookings/        # Booking management
│   │   ├── halls/            # Hall management
│   │   ├── users/           # User management
│   │   └── send-*/          # Email notifications
│   ├── auth/                # Authentication pages
│   ├── availability/        # Hall availability checker
│   ├── booking-form/       # Booking creation form
│   ├── halls-dashboard/     # User hall dashboard
│   ├── models/              # MongoDB schemas
│   │   ├── Booking.ts
│   │   ├── Hall.ts
│   │   └── User.ts
│   └── lib/                 # Utility functions
│       └── mongoose.ts      # Database connection
├── public/
│   └── halls/               # Hall images
├── .env.local               # Environment variables (create this)
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

## 💻 Usage

### For Users

1. **Sign Up**
   - Navigate to `/auth`
   - Click "Sign Up"
   - Use your `@cutmap.ac.in` email address
   - Create your account

2. **Browse Halls**
   - Go to `/halls-dashboard`
   - View available halls
   - Check hall details and images

3. **Check Availability**
   - Click "Check Availability"
   - Select a date
   - View available time slots

4. **Book a Hall**
   - Select a hall and time slot
   - Fill in booking details
   - Submit your request
   - Receive email confirmation

5. **View Bookings**
   - Access "My Bookings" from dashboard
   - Track booking status
   - Receive email updates

### For Administrators

1. **Login**
   - Use admin credentials:
     - Email: `221801390010@cutmap.ac.in`
     - Password: `Admin@123`

2. **Manage Halls**
   - Navigate to "Hall Management"
   - Add new halls with specifications
   - Edit or delete existing halls

3. **Review Bookings**
   - View bookings by individual halls
   - Approve or reject pending requests
   - Monitor all bookings system-wide

4. **User Management**
   - View registered users
   - Monitor user activity

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password
- `GET /api/auth/verify-reset-token` - Verify reset token

### Bookings
- `GET /api/bookings` - Get all bookings (with optional filters)
- `POST /api/bookings` - Create new booking
- `PATCH /api/bookings` - Update booking status

### Halls
- `GET /api/halls` - Get all halls (auto-initializes default halls)
- `POST /api/halls` - Create new hall
- `PUT /api/halls` - Update hall
- `DELETE /api/halls?id={hallId}` - Delete hall

### Users
- `GET /api/users` - Get all users

### Email
- `POST /api/send-booking-notification` - Notify admin of new booking
- `POST /api/send-booking-status` - Notify user of status change
- `POST /api/test-email` - Test email configuration
- `GET /api/debug-email` - Check email configuration status

## 🎯 Features Overview

### Default Halls
The system automatically initializes with four default halls:
- **Gallery Hall 1** - Block C, 1st Floor (100-120 people)
- **Gallery Hall 2** - Block C, 1st Floor (100-120 people)
- **Board Room** - Block B, Ground Floor (30-50 people)
- **B 05** - Main Building, 2nd Floor (Up to 200 people)

### Booking System
- **Conflict Detection**: Prevents double-booking of the same hall at overlapping times
- **Status Tracking**: Pending → Approved/Rejected workflow
- **Email Notifications**: Automated emails for status changes
- **Time Slot Management**: Flexible duration selection (1-8 hours)

### Security Features
- Password hashing with bcrypt
- Email domain validation (`@cutmap.ac.in`)
- Secure password reset tokens
- Session management

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Use meaningful variable and function names
- Add comments for complex logic
- Ensure responsive design
- Test all features before submitting

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Support

For support, email **221801390010@cutmap.ac.in** or create an issue in the repository.

## 🙏 Acknowledgments

- **Centurion University, Vizianagaram** - For providing the platform and requirements
- **Next.js Team** - For the amazing framework
- **MongoDB** - For the robust database solution
- **Tailwind CSS** - For the beautiful styling framework

---

<div align="center">
  <p>Made with ❤️ for Centurion University, Vizianagaram</p>
  <p>© 2024 HallMate - Hall Management System</p>
</div>
