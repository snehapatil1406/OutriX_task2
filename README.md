# OutriX_task2
# Hotel Booking Authentication System  

A **Login & Signup system** for a Hotel Booking website, built with **HTML, CSS, and JavaScript**.  
This project demonstrates how a simple authentication flow works using **localStorage** for storing user credentials.  

---

## Features  
✅ **Signup Page** – Users can register with name, email, and password.  
✅ **Password Validation** – Ensures password & confirm password match.  
✅ **Login Page** – Verifies credentials against stored data.  
✅ **Error Handling** – Alerts for wrong credentials or password mismatch.  
✅ **Dashboard Redirect** – Successful login/signup takes the user to a dashboard.  
✅ **Orange-Themed UI** – Modern split layout design (welcome text + form).  

---

## Tech Stack  
- **HTML5** → Structure of the pages  
- **CSS3** → Styling & layout (orange theme, split screen)  
- **JavaScript (Vanilla JS)** → Form validation, localStorage authentication, redirects  

---

## How Authentication Works  
1. On signup, credentials (email + password) are stored in **localStorage**.  
2. On login, entered credentials are compared with stored ones.  
3. If correct → redirect to `dashboard.html`.  
4. If incorrect → error message is shown.

---


## Project Structure  
│── index.html # Login page
│── signup.html # Signup page
│── dashboard.html # Dashboard after login/signup
│── style.css # Styling (orange theme)
│── script.js # Logic for validation & authentication
