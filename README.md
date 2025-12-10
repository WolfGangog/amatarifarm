# Amatari Farm Ltd — Digital Farming Dashboard

An interactive 3D web dashboard for real-time crop monitoring and management with payment integration.

## Features
- **3D Crop Visualization** — Real-time plant growth stages rendered with Three.js
- **Crop Management** — Plant, monitor health, moisture, and harvest forecasts
- **User Accounts** — Registration with Regular (₦80,000) and Premium (₦120,000) packages
- **Payment Integration** — Paystack API and manual bank transfer support
- **Email Notifications** — Formspree integration for planting alerts
- **Dark Mode** — Full theme support with localStorage persistence
- **Responsive Design** — Works on desktop and mobile

## Files
- `3_d_digital_farming_site.html` — Main dashboard
- `login.html` — User authentication
- `signup.html` — Account creation & package selection
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy

## Usage
1. Open `login.html` in a browser
2. Sign up with name, email, phone, and select a package
3. Complete payment (Paystack or bank transfer)
4. Log in and navigate to the dashboard
5. Select crops, click "Plant Selected" to start monitoring

## Payment Setup
- **Paystack**: Replace `YOUR_PAYSTACK_PUBLIC_KEY` in signup.html
- **Bank Transfer**: Update account details in signup.html
- **Notifications**: Formspree endpoint configured at `https://formspree.io/f/xkgdqnkz`

## Theme & Customization
- Dark/Light mode toggle persistent via localStorage
- CSS variables in each HTML file (`--accent`, `--bg`, `--card`, etc.)
- Crop data in `3_d_digital_farming_site.html` (easily extendable)

## License
MIT

## Contact
gibsontheophilus4@gmail.com

---
Amatari Farm Ltd • 2025