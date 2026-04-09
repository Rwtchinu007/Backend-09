# Authentication, Authorization, Validation, Verification

---

## 1. Authentication

### What is Authentication?
Authentication means checking who the user is.

### Examples
- Login with email and password  
- Login with OTP  
- Login with Google  

### Real-life example
Showing your ID card at the gate

### Basic Flow
1. User signs up  
2. Password is hashed  
3. User logs in  
4. Server checks password  
5. Server sends JWT token  

---

## 2. Authorization

### What is Authorization?
Authorization means checking what the user is allowed to do.

### Examples
- Only admin can delete users  
- Only logged-in users can update profile  

### Real-life example
You enter a building, but only some people can enter certain rooms

---

## 3. Validation

### What is Validation?
Validation checks if the data is correct before saving.

### Types of Validation
1. Frontend validation  
2. Backend validation  
3. Database validation  

### Mongoose Example

    email: {
      type: String,
      required: true,
      unique: true,
      match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    }

### Express Example

    if (!email || !password) {
      return res.status(400).json({ message: "All fields required" });
    }

### express-validator Example

Install:

    npm install express-validator

Usage:

    const { body, validationResult } = require("express-validator");

    app.post(
      "/register",
      body("email").isEmail(),
      body("password").isLength({ min: 6 }),
      (req, res) => {
        const errors = validationResult(req);

        if (!errors.isEmpty()) {
          return res.status(400).json({ errors: errors.array() });
        }

        res.send("Valid Data");
      }
    );

---

## 4. Verification

### What is Verification?
Verification means confirming that something is real.

It usually happens after authentication.

### Examples
- Email verification  
- OTP verification  
- Phone number verification  

### Email Verification Flow
1. User registers  
2. Server sends a verification link  
3. User clicks the link  
4. Server verifies the token  
5. Account becomes verified  

---

## Summary

- Authentication: Who are you  
- Authorization: What can you do  
- Validation: Is the data correct  
- Verification: Is it real or confirmed  