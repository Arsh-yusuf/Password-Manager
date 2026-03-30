# Passop - MERN Password Manager App

A modern, full-stack password manager built with React, Node.js, Express, and MongoDB. Passop helps you securely store and manage your website credentials with an intuitive user interface and a robust backend.

## Features

- 🔐 **Store Credentials** - Save website credentials securely in a MongoDB database.
- 📋 **Copy to Clipboard** - Quickly copy usernames and passwords with a single click.
- 💾 **MongoDB Integration** - Persistent storage for your passwords using a dedicated backend.
- 🗑️ **Delete Entries** - Remove credentials you no longer need.
- ✏️ **Edit Entries** - Update existing password entries easily.
- 🎨 **Modern UI** - Clean and responsive design with Tailwind CSS.
- ⚡ **Fast Performance** - Built with Vite and Node.js for high performance.
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile devices.

## Tech Stack

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Notifications**: React Toastify
- **UUID**: uuid

### Backend
- **Runtime**: Node.js
- **Framework**: Express
- **Database**: MongoDB (Local or Cloud)
- **Middleware**: CORS, Body-Parser, Dotenv

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- MongoDB installed and running locally on port 27017 (or configure via .env)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Passop mongodb"
```

2. **Frontend Setup**:
Install dependencies in the root directory:
```bash
npm install
```

3. **Backend Setup**:
Navigate to the backend folder and install dependencies:
```bash
cd backend
npm install
```

4. **Environment Variables**:
Create a `.env` file in the `backend` directory and add your configuration (e.g., PORT, MONGO_URI).

### Running the App

You will need to run both the backend and frontend servers simultaneously.

1. **Start Backend**:
In the `backend` directory:
```bash
node server.js
```
The backend will run at `http://localhost:3000`.

2. **Start Frontend**:
In the root directory:
```bash
npm run dev
```
The app will be available at `http://localhost:5173`.

## Available Scripts

- `npm run dev` - Start the frontend development server
- `node backend/server.js` - Start the backend Express server
- `npm run build` - Create an optimized production build for the frontend
- `npm run lint` - Run ESLint to check code quality

## Project Structure

```
Passop mongodb/
├── backend/             # Express & MongoDB backend
│   ├── .env             # Environment variables (ignored)
│   ├── server.js        # Backend entry point
│   └── package.json     # Backend dependencies
├── src/                 # React frontend source
│   ├── App.jsx          # Main application component
│   ├── Components/      # UI components (Manager, Navbar, Footer)
│   └── assets/          # Static assets
├── public/              # Public assets
├── index.html           # Frontend entry point
├── package.json         # Frontend dependencies
└── tailwind.config.js   # Tailwind CSS configuration
```

## Usage

1. **Add a Password**:
   - Enter the website URL, username, and password.
   - Click the "Save" button to store it in MongoDB.

2. **Copy Credentials**:
   - Click the copy icon next to the username or password.

3. **Edit a Password**:
   - Click the edit icon next to an entry, modify details, and save.

4. **Delete a Password**:
   - Click the delete icon to remove an entry from the database.

## Security Considerations

⚠️ **Important**: 
- Ensure your MongoDB instance is secured with a password in production.
- Use environment variables (`.env`) for sensitive data like connection strings.
- This application is intended for personal use and learning. For production use with highly sensitive data, implement stronger encryption and authentication.

## Future Enhancements

- 🔒 End-to-end encryption for stored passwords
- ☁️ Integration with MongoDB Atlas
- 🔑 User authentication (Login/Sign-up)
- 🔍 Search and filter functionality
- 📑 Password categories and tags

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests to improve the project.

---

Built with ❤️ using MERN Stack
