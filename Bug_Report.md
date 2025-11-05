# 🐞 Bug Report

## Bug ID
**REG-403**

## Title
**Registration form fails to display clear error message when attempting to use an already registered email address.**

## Severity
**High** (Blocks user from proceeding and creates a confusing experience for existing users.)

---

## 👣 Steps to Reproduce

1.  Navigate to the **Registration** screen.
2.  In the Email field, enter the email address of an **existing, registered user** (e.g., `testuser@example.com`).
3.  In the Password field, enter any valid password (e.g., `Password123!`).
4.  Click the **"Register"** button.

## 🔄 Expected vs Actual Result

| Category | Description |
| :--- | :--- |
| **Expected Result** | The system should display a **clear, prominent error message** like: "This email is already registered. Please use the **Login** button to sign in." The user should not be redirected or blocked indefinitely. |
| **Actual Result** | Upon clicking "Register," the form **clears all fields** and **does not display any explicit error message** on the screen. The page remains on the Registration view, making the user believe there was a temporary error or network issue, prompting them to try again unnecessarily. |

---

## 📸 Evidence

* ****
* ****
* **[Relevant API response log showing a 409 Conflict or similar error code for 'Email Already Exists']** *(Placeholder for QA to attach the network console output)*

## 🌳 Root Cause (Initial Assessment)

* **Frontend/Backend/Both:** **Both**
    * **Backend:** The API correctly rejects the request (e.g., with HTTP 409 Conflict), but the specific error message text (payload) might be missing or generic.
    * **Frontend:** The client-side logic is **not handling the specific API error code** (e.g., 409 or 400 with a validation failure) and **failing to render the message** to the user. Instead, it seems to default to simply clearing the form.

---

## 🛠 Proposed Fix

Ensure the frontend **explicitly checks for and handles** the "email already exists" error response from the registration API endpoint, displaying a user-friendly error message that guides the existing user to the **"Login"** action.
