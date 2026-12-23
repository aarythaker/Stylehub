# STYLEHUB
AJIO-inspired original college project. Node.js 20 or 22 recommended.
1. Open folder in VS Code. Run `npm install`.
2. Copy `.env.example` to `.env` and replace SESSION_SECRET with a long random string.
3. Run `npm start` and open http://localhost:3000.
4. Demo mode prints two separate signup OTPs in the server terminal. Enter both within 5 minutes. Login uses email or international phone and password.
5. For real OTPs set DEMO_MODE=false, configure SMTP credentials (Gmail app password if supported), and Twilio account credentials and SMS-capable sender. Indian SMS delivery may require approved routes/templates and regulatory registration. Trial accounts may restrict recipients. Never expose .env or credentials.
Products use remote Unsplash image URLs, not bundled photographs. Internet is required; image availability and exact product match are not verified. Edit public/products.json to customize sample prices and products. To use your own local photos, put them in public/images and change the img function in app.js to return the local path; change the hero URL in style.css too.
Cart and wishlist are browser-local, not synchronized between users/devices. Orders and accounts are stored in SQLite. Checkout is simulated, no payments or shipping. OTP is for registration, not each login. Express session memory store is for local demonstration only; production needs HTTPS, persistent sessions, stronger abuse controls, CSRF protection and security review. No admin dashboard is included; dashboard is customer-facing.
