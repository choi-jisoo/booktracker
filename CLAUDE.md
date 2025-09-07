# BookTracker - Claude Code Configuration

This is a personal reading tracker web application built with React, Node.js/Express, and MongoDB.

## Project Structure
- **Frontend**: React (CDN) + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: MongoDB Atlas
- **Deployment**: Railway (backend) + Vercel (frontend)

## Key Features
- Book management (CRUD operations)
- Reading status tracking (읽고싶음/읽는중/완독)
- Rating and review system
- Responsive design for mobile/tablet/desktop

## Development Commands
```bash
# Frontend development (from /frontend)
cd frontend && npm run dev

# Backend development (from /backend)
cd backend && npm run dev

# Build backend (from /backend)
cd backend && npm run build

# Run tests
npm test

# Lint code
npm run lint

# Type checking
npm run typecheck
```

## Important Files
- `/frontend/src/` - Frontend React components and assets
- `/backend/src/` - Backend API routes, models, and middleware
- `/frontend/package.json` - Frontend dependencies and scripts
- `/backend/package.json` - Backend dependencies and scripts
- `.gitignore` - Git ignore patterns for both projects

## Database Schema
```javascript
Book Schema:
{
  title: String (required),
  author: String (required),
  isbn: String (optional),
  pages: Number (optional),
  genre: String (optional),
  status: Enum ['읽고싶음', '읽는중', '완독'],
  startDate: Date (optional),
  endDate: Date (optional),
  rating: Number (1-5, optional),
  review: String (optional),
  notes: String (optional)
}
```

## Development Guidelines
- Use Korean labels for book status (읽고싶음/읽는중/완독)
- Maintain responsive design principles
- Follow existing code patterns and conventions
- Test on mobile devices
- Keep the 3-file system architecture simple and maintainable