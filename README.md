# BookRental - Book Rental Platform

A comprehensive book rental platform that connects book sellers and buyers in local communities. Built with Node.js, Express, MongoDB for the backend and Angular for the frontend.

## Features

### For Sellers
- Register as a book seller with business information
- Add books for rent or sale with detailed information
- Manage book inventory with pricing options
- View and manage customer interactions
- Dashboard to track business metrics

### For Buyers
- Browse books by genre, location, and other filters
- Search for specific books or authors
- View detailed book information including condition and pricing
- Contact sellers directly
- Rate and review books
- Dashboard to track rental history

### General Features
- User authentication with JWT tokens
- Role-based access control (seller/buyer)
- Responsive design with Bootstrap
- RESTful API architecture
- Comprehensive data validation
- Modern Angular standalone components

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **CORS** - Cross-origin resource sharing
- **Express Validator** - Request validation

### Frontend
- **Angular 18+** - Frontend framework
- **TypeScript** - Programming language
- **Bootstrap 5** - CSS framework
- **RxJS** - Reactive programming
- **Angular Router** - Navigation
- **Angular Forms** - Form handling

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local installation or MongoDB Atlas)
- Angular CLI (`npm install -g @angular/cli`)

### Backend Setup

1. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

2. **Environment Configuration**
   Create a `.env` file in the backend directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/book-rental
   JWT_SECRET=your-super-secret-jwt-key-here-change-this-in-production
   JWT_EXPIRE=30d
   NODE_ENV=development
   PORT=5000
   ```

3. **Start MongoDB**
   - Local: `mongod`
   - Or use MongoDB Atlas connection string

4. **Start Backend Server**
   ```bash
   npm run dev  # For development with nodemon
   # or
   npm start    # For production
   ```

   The backend will run on `http://localhost:5000`

### Frontend Setup

1. **Install Frontend Dependencies**
   ```bash
   cd frontend
   npm install
   ```

2. **Start Angular Development Server**
   ```bash
   ng serve
   # or
   npm start
   ```

   The frontend will run on `http://localhost:4200`

### Quick Start (Both Backend & Frontend)

From the root directory:

```bash
# Install all dependencies
npm run install-all

# Start backend (in one terminal)
npm run backend

# Start frontend (in another terminal)
npm run frontend
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/verify` - Verify JWT token

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `GET /api/users/sellers` - Get list of sellers (buyers only)
- `GET /api/users/:id/books` - Get books by specific seller

### Books
- `GET /api/books` - Get all books with filtering
- `GET /api/books/:id` - Get single book
- `POST /api/books` - Create new book (sellers only)
- `PUT /api/books/:id` - Update book (owner only)
- `DELETE /api/books/:id` - Delete book (owner only)
- `GET /api/books/seller/my-books` - Get seller's books
- `POST /api/books/:id/review` - Add review to book

## Database Schema

### User Model
```javascript
{
  name: String,
  email: String,
  password: String (hashed),
  role: "seller" | "buyer",
  address: {
    street: String,
    city: String,
    state: String,
    zipCode: String,
    country: String
  },
  contact: {
    phone: String,
    alternatePhone: String
  },
  profile: {
    avatar: String,
    bio: String,
    businessName: String, // for sellers
    preferences: Object    // for buyers
  }
}
```

### Book Model
```javascript
{
  title: String,
  author: String,
  isbn: String,
  publisher: String,
  publishingYear: Number,
  genre: String,
  condition: String,
  description: String,
  images: [String],
  pricing: {
    purchasePrice: Number,
    sellingPrice: Number,
    lendingPrice: {
      daily: Number,
      weekly: Number,
      monthly: Number
    }
  },
  availability: {
    forSale: Boolean,
    forRent: Boolean,
    isAvailable: Boolean,
    quantity: Number
  },
  seller: ObjectId,
  sellerLocation: Object,
  ratings: Object,
  reviews: [Object]
}
```

## Project Structure

```
book-rental/
├── backend/
│   ├── models/          # Database models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── server.js        # Main server file
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/    # Angular components
│   │   │   ├── services/      # Angular services
│   │   │   ├── models/        # TypeScript interfaces
│   │   │   └── ...
│   │   ├── styles.css
│   │   └── ...
│   └── package.json
├── package.json         # Root package.json
└── README.md
```

## Usage

1. **Registration**: Start by registering as either a seller or buyer
2. **For Sellers**: 
   - Complete your business profile
   - Add books to your inventory
   - Set pricing for rent/sale
   - Manage customer interactions
3. **For Buyers**: 
   - Browse available books
   - Filter by location, genre, price
   - Contact sellers for rentals
   - Leave reviews after transactions

## Development

### Adding New Features
1. Backend: Add routes in `/backend/routes/`
2. Frontend: Create components in `/frontend/src/app/components/`
3. Update services for API integration
4. Add proper TypeScript interfaces

### Database Seeding
To add sample data for testing, you can create and run database seed scripts in the backend.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Contact

For questions or support, please contact the development team.

---

**Note**: This is a development version. For production deployment, ensure proper security configurations, environment variables, and database setup. 