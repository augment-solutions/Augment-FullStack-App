# Documentation Standards

## Code Documentation Requirements

### Rule 1: Write Comprehensive Docstrings for All Public APIs
Every public function, class, and module must have a docstring explaining its purpose, parameters, return values, and exceptions.

**Python - Google Style:**
```python
def calculate_discount(
    original_price: float,
    discount_percentage: float,
    customer_tier: str = "standard"
) -> float:
    """Calculate the final price after applying discount and tier benefits.
    
    This function applies a percentage discount to the original price and
    then applies additional tier-based benefits for premium customers.
    
    Args:
        original_price: The original price before any discounts (must be positive)
        discount_percentage: Discount percentage to apply (0-100)
        customer_tier: Customer tier level. Options: "standard", "premium", "vip"
            Defaults to "standard"
    
    Returns:
        The final price after all discounts have been applied, rounded to 2 decimals
    
    Raises:
        ValueError: If original_price is negative or discount_percentage is not in 0-100 range
        InvalidTierError: If customer_tier is not a valid tier level
    
    Examples:
        >>> calculate_discount(100.0, 10.0)
        90.0
        >>> calculate_discount(100.0, 10.0, "premium")
        85.5
        
    Note:
        Premium customers receive an additional 5% off, VIP customers get 10% off
        on top of the standard discount.
    """
    if original_price < 0:
        raise ValueError("Price cannot be negative")
    
    if not 0 <= discount_percentage <= 100:
        raise ValueError("Discount percentage must be between 0 and 100")
    
    tier_multipliers = {
        "standard": 1.0,
        "premium": 0.95,
        "vip": 0.90
    }
    
    if customer_tier not in tier_multipliers:
        raise InvalidTierError(f"Invalid tier: {customer_tier}")
    
    discounted = original_price * (1 - discount_percentage / 100)
    final_price = discounted * tier_multipliers[customer_tier]
    
    return round(final_price, 2)
```

**TypeScript - JSDoc:**
```typescript
/**
 * Fetches user data from the API with retry logic.
 * 
 * This function attempts to fetch user data and will retry up to 3 times
 * with exponential backoff if the request fails.
 * 
 * @param userId - The unique identifier for the user
 * @param options - Optional configuration for the request
 * @param options.includeProfile - Whether to include full profile data
 * @param options.timeout - Request timeout in milliseconds (default: 5000)
 * 
 * @returns Promise resolving to the user data
 * 
 * @throws {UserNotFoundError} When the user doesn't exist
 * @throws {NetworkError} When network request fails after all retries
 * @throws {ValidationError} When userId format is invalid
 * 
 * @example
 * ```typescript
 * const user = await fetchUserData('user-123');
 * console.log(user.name);
 * ```
 * 
 * @example
 * ```typescript
 * const user = await fetchUserData('user-123', {
 *   includeProfile: true,
 *   timeout: 10000
 * });
 * ```
 */
async function fetchUserData(
  userId: string,
  options?: {
    includeProfile?: boolean;
    timeout?: number;
  }
): Promise<User> {
  validateUserId(userId);
  
  const config = {
    includeProfile: options?.includeProfile ?? false,
    timeout: options?.timeout ?? 5000,
  };
  
  return retryWithBackoff(() => apiClient.getUser(userId, config));
}
```

### Rule 2: Maintain Inline Comments for Complex Logic
Use inline comments to explain complex algorithms, business rules, or non-obvious decisions.

**Example:**
```python
def calculate_shipping_date(order_date: datetime, destination: str) -> datetime:
    """Calculate estimated shipping date based on destination."""
    
    # Business rule: Orders placed after 2 PM are processed next business day
    cutoff_time = order_date.replace(hour=14, minute=0, second=0)
    processing_start = order_date if order_date < cutoff_time else order_date + timedelta(days=1)
    
    # Skip weekends for processing start date
    while processing_start.weekday() >= 5:  # 5 = Saturday, 6 = Sunday
        processing_start += timedelta(days=1)
    
    # Shipping duration varies by destination zone
    # Zone A (local): 1-2 days, Zone B (regional): 3-5 days, Zone C (international): 7-14 days
    zone = get_shipping_zone(destination)
    shipping_days = ZONE_SHIPPING_DAYS[zone]
    
    estimated_date = processing_start + timedelta(days=shipping_days)
    
    # Add buffer for customs clearance on international shipments
    if zone == "C":
        estimated_date += timedelta(days=2)  # Average customs delay
    
    return estimated_date
```

## Project-Level Documentation

### Rule 3: Maintain Comprehensive README Files
Every project must have a README.md with essential information for developers.

**Example README Structure:**
```markdown
# Project Name

Brief description of what this project does and its purpose.

## Features

- Feature 1: Description
- Feature 2: Description
- Feature 3: Description

## Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 14+

## Installation

### Using uv (recommended)

\`\`\`bash
# Clone the repository
git clone https://github.com/org/project.git
cd project

# Install dependencies
uv pip install -e ".[dev]"

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration
\`\`\`

### Using npm

\`\`\`bash
npm install
\`\`\`

## Configuration

Create a `.env` file with the following variables:

\`\`\`bash
DATABASE_URL=postgresql://user:pass@localhost/dbname
API_KEY=your-api-key
SECRET_KEY=your-secret-key
DEBUG=false
\`\`\`

## Usage

### Running the Development Server

\`\`\`bash
# Backend
uvicorn main:app --reload

# Frontend
npm run dev
\`\`\`

### Running Tests

\`\`\`bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/test_users.py
\`\`\`

## Project Structure

\`\`\`
project/
├── src/
│   ├── users/          # User management module
│   ├── orders/         # Order processing module
│   └── shared/         # Shared utilities
├── tests/              # Test files
├── docs/               # Additional documentation
└── scripts/            # Utility scripts
\`\`\`

## API Documentation

API documentation is available at `http://localhost:8000/docs` when running the development server.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE) file for details.
```

## API Documentation Standards

### Rule 4: Use OpenAPI/Swagger for REST APIs
Document all REST APIs using OpenAPI specification with detailed descriptions and examples.

**Example:**
```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(
    title="User Management API",
    description="API for managing user accounts and profiles",
    version="1.0.0",
    contact={
        "name": "API Support",
        "email": "api-support@example.com",
    },
    license_info={
        "name": "MIT",
    },
)

class UserCreate(BaseModel):
    """Schema for creating a new user."""
    username: str = Field(
        ...,
        min_length=3,
        max_length=50,
        description="Unique username for the account",
        example="john_doe"
    )
    email: str = Field(
        ...,
        description="User's email address",
        example="john@example.com"
    )
    full_name: str = Field(
        ...,
        description="User's full name",
        example="John Doe"
    )

class UserResponse(BaseModel):
    """Schema for user response."""
    id: str = Field(..., description="Unique user identifier")
    username: str = Field(..., description="Username")
    email: str = Field(..., description="Email address")
    full_name: str = Field(..., description="Full name")
    created_at: str = Field(..., description="Account creation timestamp")

@app.post(
    "/users",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create a new user",
    description="Create a new user account with the provided information",
    responses={
        201: {
            "description": "User created successfully",
            "content": {
                "application/json": {
                    "example": {
                        "id": "usr_123abc",
                        "username": "john_doe",
                        "email": "john@example.com",
                        "full_name": "John Doe",
                        "created_at": "2024-01-15T10:30:00Z"
                    }
                }
            }
        },
        409: {"description": "User with this email or username already exists"},
        422: {"description": "Validation error in request body"}
    },
    tags=["Users"]
)
async def create_user(user: UserCreate) -> UserResponse:
    """
    Create a new user account.
    
    This endpoint creates a new user with the provided information.
    Username and email must be unique across the system.
    """
    # Implementation
    pass
```

## Changelog and Versioning

### Rule 5: Maintain a CHANGELOG and Follow Semantic Versioning
Keep a CHANGELOG.md file and follow semantic versioning (MAJOR.MINOR.PATCH).

**Example CHANGELOG.md:**
```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- New feature in development

## [2.1.0] - 2024-01-15

### Added
- User profile picture upload functionality
- Email verification for new accounts
- Rate limiting on authentication endpoints

### Changed
- Improved error messages for validation failures
- Updated dependencies to latest versions

### Fixed
- Fixed bug where password reset tokens expired too quickly
- Corrected timezone handling in date calculations

### Security
- Implemented additional XSS protection in user-generated content

## [2.0.0] - 2023-12-01

### Added
- Complete API redesign with RESTful endpoints
- JWT-based authentication system
- Comprehensive API documentation

### Changed
- **BREAKING**: Changed authentication from session-based to JWT
- **BREAKING**: Renamed `/api/v1/user` to `/api/v2/users`

### Removed
- **BREAKING**: Removed deprecated `/auth/login-legacy` endpoint

## [1.0.0] - 2023-10-01

### Added
- Initial release
- User registration and authentication
- Basic profile management
```

