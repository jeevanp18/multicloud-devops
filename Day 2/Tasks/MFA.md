# Multi-Factor Authentication(MFA)

### What is MFA?

***"Multi-Factor Authentication (MFA) is a security check that requires two or more independent proof methods—called factors—before letting you sign in to an account. Even if someone steals or guesses your password, they still get stopped at the second hurdle."***

**Adding Multi-Factor Authentication (MFA)—also called Two-Factor Authentication (2FA)—adds a second verification step (like an authenticator app or hardware key) beyond just your password.**

Because the exact menus vary by service (such as AWS, GitHub, Google, or Microsoft), the general setup flow works across almost all platforms:

### 1. Pick Your Second Factor

Choose the strongest method the service supports:
* Authenticator App (Recommended for most users): Apps like Google Authenticator, Microsoft Authenticator, Authy, or 1Password generate time-based 6-digit codes (TOTP) offline.
* Passkeys / Hardware Security Keys (Strongest): Built-in device biometrics (Touch ID, Face ID, Windows Hello) or physical keys like YubiKey that resist phishing.
* SMS / Email Codes (Fallback only): Convenient, though less secure than apps or passkeys because messages can be intercepted.

### 2. Enable MFA in Your Account Settings

1. Sign in to the account you want to protect.
2. Open Settings or Account Management, then go to Security, Sign-in & Security, or Password and Authentication.
3. Find Two-Factor Authentication (2FA) or Multi-Factor Authentication (MFA) and click Turn on or Set up.
4. Re-enter your password when prompted to confirm it's you.

### 3. Link Your Device or App

* If using an authenticator app: Open the app on your phone, tap + (Add account), and scan the QR code shown on your screen (or paste the setup key manually).
* If using a passkey or security key: Follow your browser's prompt to plug in the key or verify with your fingerprint/face.

### 4. Verify and Save Backup Codes

1. Enter the 6-digit code from your authenticator app (or complete the key prompt) to prove the link works.
2. Save your recovery / backup codes: Download, print, or store these one-time codes in a secure password manager—they are your lifeline if you lose your phone.
