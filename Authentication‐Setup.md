# Authentication Setup

This document explains how authentication is implemented in the Workout Tracker app. It includes details about login, logout, and protecting routes for authorized users only.

---

## Overview

Authentication in the Workout Tracker app is designed to:
1. Allow users to sign in with their email and password.
2. Maintain an authenticated session across protected pages.
3. Provide logout functionality to clear the session and redirect users.

---

## Dependencies

Ensure the following dependencies are installed in your project:

```bash
npm install axios react-router-dom

