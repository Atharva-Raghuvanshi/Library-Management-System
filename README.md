# Library-Management-System
Library Management System (React Port)

This project is a modern web-based interface for a Library Management System, ported from a legacy C console application. It retains the original logic and data structures while providing a responsive UI and cloud-based data persistence.

Features

Modern Dashboard: Clean UI built with React and Tailwind CSS.

Role-Based Access:

User: Register, login, search books, and view the catalog.

Owner (Admin): Special login credentials (atharva9511 / Atharva@9511) to manage users and view all data.

Cloud Persistence: Uses Firebase Firestore instead of local binary files (.dat) for saving books and users.

Legacy Logic: Preserves specific validation and search algorithms from the original C source code.

Tech Stack

Frontend: React, Tailwind CSS

Icons: Lucide React

Backend/Database: Firebase (Authentication & Firestore)

Getting Started

Prerequisites

Node.js (v14 or higher)

npm or yarn

Installation

Clone the repository:

git clone [https://github.com/your-username/library-management-system.git](https://github.com/your-username/library-management-system.git)
cd library-management-system


Install dependencies:

npm install


Configure Firebase:

Create a file named firebaseConfig.js in the src folder.

Paste your Firebase project configuration keys there.

Run the development server:

npm run dev


Original C Implementation

This project mimics the behavior of the original C structures:

typedef struct {
    int id;
    char title[100];
    char author[100];
    int year;
    float price;
} Book;
