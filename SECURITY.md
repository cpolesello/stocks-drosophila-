# Security Policy

## Reporting a Vulnerability

This is a personal research tool (Drosophila stock management, CNRS). If you believe you have found a security issue, please report it by email to the repository owner rather than opening a public issue.

## Scope

- The Firebase Web API key visible in the client code is **public by design**. It only identifies the Firebase project; it grants no access on its own.
- Data access is controlled by:
  - **Firestore Security Rules**: `allow read, write: if request.auth != null` (Google sign-in required)
  - **Authorized domains** in Firebase Authentication (restricted to the owner's GitHub Pages domain)
- Only authenticated users can read or write stock data.

## Out of scope

- The Firebase `apiKey` value itself (public identifier, not a secret)
- Denial-of-service or quota exhaustion on the free Spark plan
