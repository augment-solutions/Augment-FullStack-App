# Security Best Practices

## Input Validation and Sanitization

### Rule 1: Validate and Sanitize All User Input
Never trust user input. Always validate, sanitize, and use parameterized queries to prevent injection attacks.

**Example - SQL Injection Prevention:**
```python
# ❌ Bad - Vulnerable to SQL injection
def get_user(username: str):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return db.execute(query)

# ✅ Good - Using parameterized queries
def get_user(username: str) -> Optional[User]:
    query = "SELECT * FROM users WHERE username = :username"
    return db.execute(query, {"username": username}).first()

# ✅ Good - Using ORM
from sqlalchemy import select

def get_user(username: str) -> Optional[User]:
    stmt = select(User).where(User.username == username)
    return db.session.execute(stmt).scalar_one_or_none()
```

**Example - Input Validation:**
```python
from pydantic import BaseModel, EmailStr, validator, Field
from typing import Optional
import re

class UserRegistration(BaseModel):
    username: str = Field(..., min_length=3, max_length=50)
    email: EmailStr
    password: str = Field(..., min_length=12)
    phone: Optional[str] = None
    
    @validator('username')
    def validate_username(cls, v):
        # Only allow alphanumeric and underscores
        if not re.match(r'^[a-zA-Z0-9_]+$', v):
            raise ValueError('Username must contain only letters, numbers, and underscores')
        return v
    
    @validator('password')
    def validate_password_strength(cls, v):
        # Require at least one uppercase, lowercase, digit, and special char
        if not re.search(r'[A-Z]', v):
            raise ValueError('Password must contain at least one uppercase letter')
        if not re.search(r'[a-z]', v):
            raise ValueError('Password must contain at least one lowercase letter')
        if not re.search(r'\d', v):
            raise ValueError('Password must contain at least one digit')
        if not re.search(r'[!@#$%^&*(),.?":{}|<>]', v):
            raise ValueError('Password must contain at least one special character')
        return v
    
    @validator('phone')
    def validate_phone(cls, v):
        if v is not None:
            # Remove common formatting characters
            cleaned = re.sub(r'[\s\-\(\)]', '', v)
            if not re.match(r'^\+?[1-9]\d{9,14}$', cleaned):
                raise ValueError('Invalid phone number format')
        return v
```

**Example - XSS Prevention:**
```typescript
// ❌ Bad - Vulnerable to XSS
function displayUserComment(comment: string) {
  document.getElementById('comment').innerHTML = comment;
}

// ✅ Good - Using textContent
function displayUserComment(comment: string) {
  const element = document.getElementById('comment');
  if (element) {
    element.textContent = comment;
  }
}

// ✅ Good - Using React (auto-escapes)
const CommentDisplay = ({ comment }: { comment: string }) => {
  return <div className="comment">{comment}</div>;
};

// ✅ Good - If HTML is needed, use sanitization library
import DOMPurify from 'dompurify';

function displaySanitizedHTML(html: string) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p'],
    ALLOWED_ATTR: ['href']
  });
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

## Authentication and Authorization

### Rule 2: Implement Proper Authentication and Authorization
Use established authentication mechanisms and always verify authorization before granting access to resources.

**Example - JWT Authentication:**
```python
from datetime import datetime, timedelta
from typing import Optional
import jwt
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

SECRET_KEY = os.getenv("JWT_SECRET_KEY")  # Never hardcode!
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verify a password against its hash."""
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    """Hash a password for storage."""
    return pwd_context.hash(password)

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    """Create a JWT access token."""
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(token: str) -> Optional[dict]:
    """Verify and decode a JWT token."""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except jwt.ExpiredSignatureError:
        return None
    except jwt.JWTError:
        return None
```

**Example - Authorization Decorator:**
```python
from functools import wraps
from fastapi import HTTPException, status, Depends
from typing import List

def require_roles(allowed_roles: List[str]):
    """Decorator to check if user has required roles."""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user: User = Depends(get_current_user), **kwargs):
            if not any(role in current_user.roles for role in allowed_roles):
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail="Insufficient permissions"
                )
            return await func(*args, current_user=current_user, **kwargs)
        return wrapper
    return decorator

# Usage
@app.delete("/users/{user_id}")
@require_roles(["admin", "user_manager"])
async def delete_user(user_id: str, current_user: User = Depends(get_current_user)):
    """Delete a user (admin only)."""
    await user_service.delete_user(user_id)
```

## Secrets Management

### Rule 3: Never Hardcode Secrets - Use Environment Variables or Secret Managers
Never commit secrets to version control. Use environment variables or dedicated secret management services.

**Example:**
```python
# ❌ Bad - Hardcoded secrets
DATABASE_URL = "postgresql://admin:password123@localhost/mydb"
API_KEY = "sk_live_abc123xyz789"

# ✅ Good - Using environment variables
import os
from typing import Optional

def get_env_variable(var_name: str, default: Optional[str] = None) -> str:
    """Get environment variable or raise error if not found."""
    value = os.getenv(var_name, default)
    if value is None:
        raise ValueError(f"Required environment variable {var_name} is not set")
    return value

DATABASE_URL = get_env_variable("DATABASE_URL")
API_KEY = get_env_variable("API_KEY")
SECRET_KEY = get_env_variable("SECRET_KEY")

# ✅ Good - Using pydantic settings
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    api_key: str
    secret_key: str
    debug: bool = False
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

settings = Settings()
```

**Example - .env file (never commit this!):**
```bash
# .env (add to .gitignore!)
DATABASE_URL=postgresql://user:pass@localhost/db
API_KEY=sk_live_abc123xyz789
SECRET_KEY=your-secret-key-here
DEBUG=false
```

**Example - .gitignore:**
```
# Environment variables
.env
.env.local
.env.*.local

# Secrets
secrets/
*.key
*.pem
credentials.json
```

## Dependency Security

### Rule 4: Regularly Scan and Update Dependencies
Keep dependencies up to date and scan for known vulnerabilities regularly.

**Example - Python:**
```bash
# Install security scanning tools
uv pip install safety pip-audit

# Scan for known vulnerabilities
safety check
pip-audit

# Update dependencies
uv pip install --upgrade package-name

# Use dependabot or renovate for automated updates
```

**Example - GitHub Dependabot configuration:**
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
    reviewers:
      - "security-team"
    labels:
      - "dependencies"
      - "security"
```

**Example - Node.js:**
```bash
# Audit dependencies
npm audit
npm audit fix

# Use specific versions in package.json
{
  "dependencies": {
    "express": "4.18.2",  # Exact version
    "lodash": "~4.17.21"  # Patch updates only
  }
}
```

### Rule 5: Implement Rate Limiting and Request Validation
Protect APIs from abuse with rate limiting and request size limits.

**Example:**
```python
from fastapi import FastAPI, Request, HTTPException
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/api/login")
@limiter.limit("5/minute")  # Max 5 login attempts per minute
async def login(request: Request, credentials: LoginCredentials):
    """Login endpoint with rate limiting."""
    user = await authenticate_user(credentials.username, credentials.password)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")
    return create_access_token({"sub": user.id})

@app.post("/api/data")
@limiter.limit("100/hour")  # Max 100 requests per hour
async def create_data(request: Request, data: DataModel):
    """Create data with rate limiting."""
    return await data_service.create(data)
```

