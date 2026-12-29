# 🏪 City Electronics Management System

A Java Swing desktop application for an electronics store, with separate Admin and Customer portals.

## ✨ Features

**Customer**
- Sign up and log in
- Browse products with image, price and live stock
- Calculate an itemised bill with 5% tax
- Save the bill as a PDF

**Admin**
- Add, update and remove products with images
- Password reset using an email OTP

## 🧭 App Flow

```mermaid
flowchart TD
    W([Welcome]) --> A[Admin Login]
    W --> C[Customer Login / Sign Up]
    A --> AD[Manage Products]
    C --> CD[Shop and Bill]
    AD --> F[(products.txt)]
    CD --> F
```

## 🛠️ Built With
Java 8 · Swing · NetBeans · JavaMail · Text file storage

## 🚀 How to Run
1. Clone this repository and open it in NetBeans.
2. Add the JavaMail library (`javax.mail.jar`) to the project.
3. For password reset, set the `ADMIN_EMAIL` and `MAIL_APP_PASSWORD` environment variables.
4. Run the project.

Default admin login for this demo: `admin` / `1234`

## 📌 Limitations
- Passwords are stored as plain text.
- Product images use local file paths.

## 👩‍💻 Author
[Priyanka Mathiyalakan](https://github.com/priyanka20041012ai-cloud)
