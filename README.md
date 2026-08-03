

# E-commerce Website Clone

## Overview
A full-featured e-commerce web application built with React and Firebase. This project provides a complete shopping experience including user authentication, product catalog browsing, a dynamic shopping basket, and a checkout interface. Designed as an educational clone to demonstrate modern frontend architecture and state management.

## Features
- 🔐 **User Authentication**: Secure sign-in and account creation powered by Firebase Auth
- 🛍️ **Product Catalog**: Dynamic grid layout showcasing products with images, titles, and prices
- 🛒 **Shopping Basket**: Real-time add/remove functionality with global state management
- 💳 **Checkout Page**: Order summary with itemized list and subtotal calculation
- 📱 **Responsive UI**: Clean, mobile-friendly interface built with React Router and CSS
- ☁️ **Firebase Hosting**: Configured for seamless deployment to Firebase Hosting

## Tech Stack
- **Frontend Framework**: React v16
- **Routing**: React Router DOM v5
- **State Management**: React Context API + `useReducer` (Custom data layer)
- **Authentication & Hosting**: Firebase
- **UI Components**: MDBReact (Material Design Bootstrap for React)
- **Styling**: Plain CSS
- **Build Tool**: Create React App (CRA)

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Firebase CLI (for deployment)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/AhmedAbdelhak1/Ecommerce-website.git
   cd ecomerce-clone
   ```
2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

### Configuration
⚠️ **Important Security Note**: The provided `src/firebase.js` file contains hardcoded Firebase credentials. For production or personal use, you should move these values to a `.env` file and reference them using environment variables to prevent exposing sensitive API keys.

Example `.env` file:
```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
...
```
Update `src/firebase.js` to use `process.env.REACT_APP_*` accordingly.

## Usage

### Development
Start the local development server with hot-reloading:
```bash
npm start
```
Open [http://localhost:3000](http://localhost:3000) in your browser. The app will automatically reload if you make edits.

### Testing
Run the built-in test suite:
```bash
npm test
```

### Build for Production
Generate an optimized production bundle:
```bash
npm run build
```
The optimized files will be placed in the `build/` directory, ready for deployment.

## Deployment
This project is pre-configured for Firebase Hosting. Deploy the production build using the Firebase CLI:
```bash
firebase login
firebase deploy
```
The `firebase.json` configuration routes all paths to `index.html`, ensuring client-side routing works correctly in production.

## Project Structure
```
ecomerce-clone/
├── public/              # Static assets & HTML template
├── src/
│   ├── components/      # UI components (Header, Footer, Login, etc.)
│   ├── Home.js          # Product catalog view
│   ├── Checkout.js      # Shopping cart & checkout view
│   ├── StateProvider.js # Global state context
│   ├── reducer.js       # State reducer logic (basket & user)
│   ├── firebase.js      # Firebase configuration
│   └── App.js           # Router & main layout
├── package.json         # Project dependencies & scripts
└── firebase.json        # Firebase hosting configuration
```

## Scripts
| Command | Description |
|---------|-------------|
| `npm start` | Runs the app in development mode |
| `npm test` | Launches the test runner in interactive watch mode |
| `npm run build` | Bundles the app for production |
| `npm run eject` | Removes CRA build config (one-way operation) |

## License
This project is for educational purposes. Feel free to fork, modify, and use it for learning React and e-commerce frontend development.
