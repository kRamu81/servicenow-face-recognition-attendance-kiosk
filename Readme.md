# Face Recognition Attendance Kiosk using ServiceNow

A face recognition-based student attendance system built using **ServiceNow Service Portal** and **face-api.js**.

This project demonstrates how facial recognition can be integrated with ServiceNow to automate student attendance and reduce manual attendance tracking.

## Project Overview

The Face Recognition Attendance Kiosk allows students to mark their attendance through facial recognition.

Students enroll their faces, and the system compares captured facial features with stored face descriptors to identify students and record attendance.

## Key Features

- **Face Enrollment:** Register student faces using facial samples.
- **Face Recognition:** Identify enrolled students through the kiosk camera.
- **Duplicate Prevention:** Prevent duplicate attendance records.
- **Automated Attendance:** Record attendance after successful recognition.
- **Attendance Dashboard:** View attendance records and status.
- **Service Portal:** Provide an interface for enrollment and attendance.

## Technology Stack

| Technology | Purpose |
|---|---|
| ServiceNow | Application platform |
| Service Portal | User interface |
| JavaScript | Application logic |
| face-api.js | Face detection and recognition |
| HTML & CSS | Portal design |
| ServiceNow Tables | Student and attendance records |
| ServiceNow Server Scripts | Backend processing |

## Application Modules

### 1. Student Management
Manage student information and enrollment details.

### 2. Face Enrollment
Capture facial samples and generate face descriptors for recognition.

### 3. Attendance Kiosk
Recognize enrolled students through a camera-based interface and record attendance.

### 4. Attendance Dashboard
Display student attendance information and recorded entries.

## How It Works

1. Student information is registered in ServiceNow.
2. The student enrolls their face using the enrollment portal.
3. Facial descriptors are generated using face-api.js.
4. The student accesses the attendance kiosk.
5. The system compares the captured face with enrolled descriptors.
6. When a matching student is identified, attendance is recorded.
7. Duplicate attendance entries are prevented.

## Service Portal Pages

- `attendance_enrol` – Student face enrollment
- `attendance_kiosk` – Facial recognition attendance kiosk
- `attendance_dashboard` – Attendance monitoring dashboard

## Project Screenshots

Add screenshots of the enrollment page, attendance kiosk, and dashboard here.

## Security and Privacy

This project is intended as a learning and demonstration application.

Facial descriptors are sensitive biometric information. Use consent, role-based access controls, and appropriate data protection measures. Avoid uploading real student biometric data, credentials, or private instance information to GitHub.

## Future Enhancements

- Improved face recognition accuracy
- Attendance analytics and reports
- Better mobile responsiveness
- Additional security and privacy controls

## Disclaimer

This project is for educational and demonstration purposes. It should not be treated as a production-ready biometric authentication system without additional security, privacy, and accuracy testing.

## Author

**K. Ramu**

GitHub: [kRamu81](https://github.com/kRamu81)

Built as a ServiceNow development project.
