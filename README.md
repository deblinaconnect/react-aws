# React AWS Dogs & Posts App

A modern React + Vite social media application that combines user authentication with a dog-sharing community platform. Users can create posts, view other users' posts, and manage their dog profiles.

## Project Overview

This is a full-stack social platform built with React 18 and Vite, featuring:
- **User Authentication**: Secure login and registration system with JWT tokens
- **Posts Feed**: Create, view, and interact with posts from the community
- **Dog Profiles**: Manage and view user dog information with breed and age details
- **Protected Routes**: Authentication-required pages for authenticated users only
- **Responsive Design**: Clean UI built with CSS modules

## Tech Stack

- **Frontend Framework**: React 18.2.0
- **Build Tool**: Vite 5.2.0
- **Routing**: React Router DOM 6.22.3
- **HTTP Client**: Axios 1.6.8
- **State Management**: React Context API
- **Development**: ESLint, React Hooks linting

## Project Structure

```
src/
├── auth/                  # Authentication system
│   ├── AuthContext.jsx    # Global auth state & JWT token management
│   ├── LoginPage.jsx      # Login form page
│   ├── RegisterPage.jsx   # Registration form page
│   ├── ProtectedRoute.jsx # Route wrapper for authenticated users only
│   └── NotFound.jsx       # 404 page
├── posts/                 # Social feed features
│   ├── PostsList.jsx      # Infinite scroll posts feed with create post
│   └── PostDetails.jsx    # Individual post view with details
├── dogs/                  # Dog profile management
│   ├── UserDogs.jsx       # View specific user's dogs
│   └── DogsAccount.jsx    # Manage your own dog profiles
├── nav/                   # Navigation components
│   └── Navbar.jsx         # Top navigation bar
├── App.jsx                # Main app with route configuration
├── main.jsx               # React DOM entry point
├── App.css                # Global and component styles
└── index.css              # Base styling

public/
└── Images/                # Static assets
```

## Key Features

### Authentication (`auth/`)
- JWT-based authentication with token storage in localStorage
- Login/Register pages with form validation
- Protected routes that redirect to login if not authenticated
- Automatic token refresh and logout functionality
- User image storage for profile pictures

### Posts Feed (`posts/`)
- Paginated infinite scroll for posts
- Create new posts with content
- View post details with full information
- Fallback images for missing post images
- Real-time updates and error handling

### Dog Management (`dogs/`)
- View user's own dog collection on account page
- Browse other users' dog profiles by user ID
- Display dog details: name, breed, age
- Linked from posts to view specific user's dogs

### Navigation (`nav/`)
- Dynamic navbar with authentication state awareness
- Route-based navigation links
- Responsive header

## Available Routes

| Route | Auth Required | Description |
|-------|---|---|
| `/` | No | Root redirect to login |
| `/login` | No | User login page |
| `/register` | No | New user registration |
| `/posts` | Yes | Main posts feed |
| `/posts/:postId` | Yes | Individual post details |
| `/account` | Yes | Your dog account/profiles |
| `/dogs/:user_id` | Yes | View specific user's dogs |

## Getting Started

### Prerequisites
- Node.js 16+ and npm

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd react-aws
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file with your API URL:
```
VITE_API_URL=http://your-backend-api-url
```

### Development

Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Building

Build for production:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## API Integration

The app communicates with a backend API (appears to be Django/FastAPI based on endpoints):

**Authentication Endpoints:**
- `POST /auth/token/` - Login with username and password
- `POST /auth/register/` - User registration

**Posts Endpoints:**
- `GET /posts/?page={page}` - Fetch paginated posts
- `POST /posts/` - Create new post

**Dogs Endpoints:**
- `GET /dogs/{user_id}` - Fetch user's dogs
- `POST /account/dogs/` - Create/manage your dogs

All requests include Bearer token authorization header.

## Environment Variables

Create a `.env.local` file:
```
VITE_API_URL=http://localhost:8000
```

## Linting

Run ESLint to check code quality:
```bash
npm run lint
```

## Notes

- All authenticated pages redirect to login if user is not authenticated
- JWT token is stored in localStorage with key `token`
- User image URL is stored in localStorage with key `user_image`
- Fallback image (`./Images/example.png`) is used when post images fail to load
- The app uses infinite scroll pagination for the posts feed