# Inkspire

A modern blogging platform for creators and readers.

## Tech Stack

**Frontend:** React, TypeScript, Tailwind CSS, Vite  
**Backend:** Node.js, Express, MongoDB  
**Auth:** JWT

## Quick Start

### Backend Setup

```bash
cd server
npm install

# Create .env file with:
# PORT=5000
# MONGODB_URI=your_mongodb_connection_string
# JWT_SECRET=your_secret_key

npm start
```

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

## Project Structure

```
 client/          # React frontend
    src/
       components/
       pages/
       lib/

 server/          # Express backend
     models/
     routes/
     middleware/
```

## Environment Variables

**Backend (.env)**

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/inkspire
JWT_SECRET=your_secret_key
```

## License

MIT
