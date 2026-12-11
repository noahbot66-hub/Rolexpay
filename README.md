# Rolexpay VTU Website

A full-stack Virtual Top-up (VTU) platform built with React and Express.js.

## Project Structure

```
rolexpay-vtu-website/
├── client/                 # React frontend
│   ├── public/            # Static files
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── styles/        # CSS files
│   │   ├── App.jsx
│   │   └── index.js
│   └── package.json
├── server/                # Express backend
│   ├── routes/            # API routes
│   ├── controllers/       # Route controllers
│   ├── models/            # Database models
│   ├── index.js          # Server entry point
│   ├── .env              # Environment variables
│   └── package.json
├── .gitignore
└── README.md
```

## Features

- **User Management**: Register, login, and manage user profiles
- **VTU Services**: Browse available services (airtime, data, utilities)
- **Transactions**: Track transaction history
- **Secure API Architecture**: JWT authentication, rate limiting, helmet headers, XSS protection, and validation
- **Responsive Design**: Mobile-friendly interface

## Getting Started

### Prerequisites

- Node.js (v14+)
- npm or yarn

### Installation

1. **Install Backend Dependencies**

```bash
cd server
npm install
```

2. **Install Frontend Dependencies**

```bash
cd client
npm install
```

### Running the Project

1. **Start Backend Server**

```bash
cd server
npm run dev
```

The API will be available at `http://localhost:5000`

2. **Start Frontend Development Server** (in a new terminal)

```bash
cd client
npm start
```

The app will open at `http://localhost:3000`

## API Endpoints

- `GET /api/health` - Health check
- `GET /api/services` - List all VTU services
- `GET /api/services/:id` - Get service details
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get authenticated user profile (requires JWT)
- `POST /api/transactions/create` - Create transaction (requires JWT)
- `GET /api/transactions/:transactionId` - Get transaction details (requires JWT)

## Environment Variables

Create a `.env` file in the `server` directory:

```
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/rolexpay_vtu
JWT_SECRET=your_jwt_secret_key_here
API_KEY=your_api_key_here
```

## Next Steps

1. Set up MongoDB database
2. Implement authentication (JWT)
3. Add payment processing
4. Create database models
5. Add comprehensive error handling
6. Write unit tests
7. Deploy to production

## License

ISC
