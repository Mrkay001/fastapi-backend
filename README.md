# FastAPI Backend Service

High-performance REST API backend with async support, database integration, and production-ready patterns.

## Overview

This is a production-grade FastAPI application demonstrating:
- Async request handling
- Database integration (SQLAlchemy)
- Authentication & authorization
- Input validation with Pydantic
- Comprehensive error handling
- API documentation
- Performance optimization

## Features

- **Async/Await**: Non-blocking I/O for high throughput
- **Database ORM**: SQLAlchemy with async support
- **Authentication**: JWT token-based auth
- **Validation**: Pydantic models for request/response
- **Error Handling**: Standardized error responses
- **Rate Limiting**: Built-in rate limit middleware
- **Monitoring**: Request logging and metrics
- **Documentation**: Auto-generated OpenAPI docs
- **Testing**: Comprehensive test suite included

## Quick Start

### Installation

```bash
git clone https://github.com/yourusername/fastapi-backend.git
cd fastapi-backend
pip install -r requirements.txt
```

### Run Development Server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Visit: http://localhost:8000/docs (interactive API docs)

### Run Production Server

```bash
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

## Project Structure

```
fastapi-backend/
├── app/
│   ├── __init__.py
│   ├── main.py              # Application entry point
│   ├── config.py            # Configuration management
│   ├── database.py          # Database setup
│   ├── models.py            # SQLAlchemy models
│   ├── schemas.py           # Pydantic schemas
│   ├── dependencies.py      # Dependency injection
│   ├── middleware.py        # Custom middleware
│   ├── utils.py             # Helper functions
│   └── api/
│       ├── auth.py          # Authentication routes
│       ├── users.py         # User routes
│       ├── items.py         # Item routes
│       └── health.py        # Health check
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_users.py
│   └── test_items.py
├── requirements.txt
├── docker-compose.yml
└── README.md
```

## Configuration

Environment variables (.env):

```
DATABASE_URL=postgresql://user:password@localhost/dbname
SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
ENVIRONMENT=development
```

## API Examples

### Authentication

```bash
# Register
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "secure_pass"}'

# Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "secure_pass"}'
```

### Protected Routes

```bash
# Get current user
curl http://localhost:8000/api/users/me \
  -H "Authorization: Bearer YOUR_TOKEN"

# Create item
curl -X POST http://localhost:8000/api/items \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "My Item", "description": "Description"}'
```

## Database Migrations

```bash
# Create migration
alembic revision --autogenerate -m "Add new column"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app

# Run specific test
pytest tests/test_users.py -v

# Run with markers
pytest -m "not slow"
```

## Performance Optimization

### Connection Pooling

```python
engine = create_async_engine(
    DATABASE_URL,
    echo=False,
    pool_size=20,
    max_overflow=0,
    pool_recycle=3600
)
```

### Caching

```python
from fastapi_cache2 import FastAPICache2
from fastapi_cache2.backends.redis import RedisBackend

@cached(expire=60)
async def get_items():
    return await db.get_items()
```

### Query Optimization

```python
# Use selectinload for relationships
stmt = select(User).options(selectinload(User.items))
```

## Monitoring & Logging

```python
import logging

logger = logging.getLogger(__name__)

@app.get("/api/items")
async def get_items():
    logger.info("Fetching items")
    items = await db.get_items()
    logger.info(f"Retrieved {len(items)} items")
    return items
```

## Security

- **Password Hashing**: Bcrypt with salt
- **JWT Tokens**: Signed tokens with expiration
- **CORS**: Configured for specific origins
- **Input Validation**: Pydantic automatic validation
- **SQL Injection Prevention**: Parameterized queries (ORM)
- **Rate Limiting**: Per-endpoint rate limits

### CORS Configuration

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Deployment

### Docker

```bash
docker build -t fastapi-backend .
docker run -p 8000:8000 fastapi-backend
```

### Docker Compose

```bash
docker-compose up -d
```

### Kubernetes

```bash
kubectl apply -f k8s/
```

## Troubleshooting

### Database Connection Issues

```python
# Test connection
from app.database import engine

async def test_connection():
    async with engine.begin() as conn:
        await conn.execute(text("SELECT 1"))
        print("Connection successful")
```

### Slow Queries

```python
# Add query logging
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)
```

## Contributing

1. Fork repository
2. Create feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -m 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Open Pull Request

## License

MIT License

## Support

- Documentation: [Docs](https://fastapi-docs.example.com)
- Issues: [GitHub Issues](https://github.com/yourusername/fastapi-backend/issues)
- Email: caleb@example.com

## Roadmap

- [ ] WebSocket support
- [ ] GraphQL endpoint
- [ ] Advanced caching strategies
- [ ] Multi-tenancy support
- [ ] Event streaming integration
