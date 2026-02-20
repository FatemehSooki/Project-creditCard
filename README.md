# [Project-creditCard](https://fatemehsooki.github.io/Project-creditCard/)

# 💳 Interactive Bank Payment Gateway (Frontend Simulation)

An interactive front-end simulation of a bank payment gateway interface built with **HTML, Tailwind CSS, and Vanilla JavaScript**.

This project focuses on user experience design, real-time visual feedback, and event-driven UI architecture — without relying on external frameworks.

---

## 🧩 Problem Statement

Traditional payment forms often feel static and disconnected from user input.  
The goal of this project was to:

- Create a more engaging and responsive payment experience
- Provide real-time visual feedback while users enter card details
- Improve usability through smart focus management
- Simulate dynamic UI changes based on selected banking providers

---

## 🚀 Key Features & UX Decisions

### 1. Real-Time Card Visualization
As users type their card number, CVV2, and expiration date, the information is rendered live on the card preview.

**Why?**  
Immediate feedback reduces input errors and improves confidence.

---

### 2. Smart Input Flow
- Card number split into 4 sections
- Automatic focus shift after 4 digits
- Expiration month auto-focuses to year

**Why?**  
Minimizes friction and mirrors real-world payment behavior.

---

### 3. Dynamic Bank Switching
Selecting a different bank updates the card UI instantly.

**Implementation Strategy:**
- Radio button event listeners
- Conditional rendering via DOM manipulation
- Controlled display toggling

---

### 4. OTP Cooldown Mechanism
The “Dynamic Password” button disables itself for 2 minutes after being clicked.

**Technical Approach:**
- Button state control
- `setTimeout` for cooldown logic
- Prevents repeated triggering

---

## 🏗 Architecture Approach

- Event-driven structure using `addEventListener`
- DOM querying grouped by responsibility
- Separation between:
  - Input handling logic
  - Display rendering logic
  - Bank selection logic
- Minimal global state
- No frameworks — pure JavaScript to demonstrate core fundamentals

---

## 🛠 Tech Stack

- HTML5  
- Tailwind CSS  
- Vanilla JavaScript  

---

## 🎯 What This Project Demonstrates

- Strong understanding of DOM manipulation
- UX-oriented thinking
- State-based UI behavior without frameworks
- Clean interaction design
- Logical event handling structure

---

## ⚠️ Disclaimer

This project is a front-end simulation only and is not connected to any real banking system.

---

## 👩🏻‍💻 Developer

- Fatemeh Sooki
- Role - Frontend

- Created - 2026-02-21

- Project Master: [Parsa Ghorbanian](https://www.instagram.com/parsa_ghorbanian_web?igsh=MXQydDAxMW05ZjgyYg==)


- How to reach me : with my [instagram](https://www.instagram.com/fatemeh_sooki?igsh=MXM4ZHBrNW55bmF0cQ==) and [linkedin](https://www.linkedin.com/in/fatemeh-sooki-197060396?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)
