# 🔐 React Login Form with useState Hook

## 🧩 Overview
This project demonstrates how to build a **login form in React** using the **useState** hook for state management.  
It shows how to capture and validate user inputs, manage form state locally, and handle submission events effectively.

## 🚀 Features
- ✏️ Controlled inputs for username and password
- ⚙️ useState for managing form data and error messages
- ✅ Input validation for empty fields
- 💻 Logs credentials to the console on successful submission
- 🎨 Styled using Tailwind CSS for a clean modern UI
- ⌨️ Press "Enter" to submit the form

## 🛠️ Technologies Used
- React.js  
- JavaScript (ES6+)  
- Tailwind CSS  

## 📦 Setup Instructions
1. Clone the repository:
   git clone https://github.com/<your-username>/react-login-form-usestate.git
Navigate to the folder:

cd react-login-form-usestate
Install dependencies:

npm install
Start the development server:

npm start
Open your browser at http://localhost:5173 (or the port shown in your terminal).

💡 How It Works
The form contains username and password input fields.

When the user types, the state updates in real time via useState.

On clicking Login or pressing Enter, the app:

Validates both fields.

Displays an error if any field is empty.

Logs the entered data to the console if valid.

🧪 Example Console Output

Username: chirayu123
Password: secret123
🧠 Learning Outcomes
Understand how to manage form inputs using useState

Implement basic input validation in React

Learn about controlled components and event handling

Use Tailwind CSS for clean UI styling

⚙️ Future Enhancements
Integrate real authentication with backend API

Add “Show Password” toggle

Include Remember Me checkbox and Forgot Password link

Add success/failure notifications