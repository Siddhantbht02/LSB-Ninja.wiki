# Developer Guide

## Database Migrations
We use Alembic to handle SQLite schema changes for `FileMetadata`.
```bash
# Generate a new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head
```

## Frontend Architecture
Built with React + Vite + MUI.

### Component Breakdown
- `PixelCard.jsx`: Interactive navigation cards using CSS grid and hover effects.
- `FileUploader.jsx`: Handles multipart/form-data assembly and progress tracking.
- `SecurityInput.jsx`: A reusable, masked password field for encryption keys.

### Environment Variables
Create a `.env` in the frontend:
```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```