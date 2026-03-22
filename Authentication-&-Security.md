# Authentication & Security Logic

The authentication system is built using **JWT (JSON Web Tokens)** and supports both traditional credential-based logins and Google OAuth2 single-sign-on (SSO).

## Overview of Authentication Flow

1. **Registration/Login**: The user provides credentials or a Google token.
2. **Validation**: The backend verifies the password or contacts Google's servers to validate the SSO token.
3. **Token Issuance**: A fast, stateless JWT access token is generated via `PyJWT`.
4. **Authorization**: The frontend attaches the token as a `Bearer` header in subsequent API requests.

---

## 1. Traditional Email/Password Setup

### Password Hashing
We use **bcrypt** for hashing passwords. 
* **The 72-Byte Limit**: By design, `bcrypt` fails if a password exceeds 72 bytes. The backend specifically intercepts requests with >72 bytes plain text and explicitly rejects them *before* bcrypt crashes, ensuring bad actors cannot crash the server using massive payloads.
* Hash verification lives entirely within `app/core/security.py`.

### Login Flow (`/auth/login`)
When a user logs in, the `login_user` utility looks up the user by email. If the user exists and the password is verified via `bcrypt.checkpw`, a JWT token is created containing the user's `sub` (email) and an `exp` (expiration time).

---

## 2. Google OAuth2 Integration

For Google Auth, the backend endpoint `/auth/google` handles validation. Flow:
1. The frontend authenticates via Google's popup and receives a Google `credential` (an ID token).
2. The frontend sends this token to the backend `/auth/google` route.
3. The backend uses Google's `google.oauth2.id_token.verify_oauth2_token` to verify the payload signature securely against Google's public client ID.

### Handling Null Hashes (The "Dual-Login" problem)
If a user registers via Google, they do **not** have a password hash in the database (`hashed_password = None`). 
If that same user attempts to log in later via the normal Email/Password form with a random password:
1. The `verify_password` function spots that `hashed_password` is `None`.
2. It safely short-circuits and returns `False` immediately.
3. The user gets a standard "Invalid email or password", keeping the platform secure without throwing internal "invalid hash" exceptions.

If an existing manual user logs in with Google, their account is seamlessly linked by attaching their `google_id` to their existing database record.

---

## 3. Protecting Routes (`get_current_user`)

To secure any endpoint, the FastAPI `Depends(get_current_user)` dependency is injected.
```python
def get_dashboard_data(user: User = Depends(get_current_user)):
    # Safely return data for this specific user
```
This middleware decodes the JWT, validates its expiration and signature, queries the database for the user, and blocks unauthorized access by raising `HTTP_401_UNAUTHORIZED`.
