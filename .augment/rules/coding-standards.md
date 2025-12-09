# Coding Standards

## Code Style and Formatting

### Rule 1: Use Automated Formatters and Linters
Always use automated code formatters and linters. Configure them in your project and run them before committing.

**Python:**
```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "A", "C4", "DTZ", "T10", "DJ", "EM", "ISC", "ICN", "G", "PIE", "T20", "PT", "Q", "RET", "SIM", "TID", "ARG", "ERA", "PD", "PGH", "PL", "TRY", "NPY", "RUF"]

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true
```

**TypeScript/JavaScript:**
```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/explicit-function-return-type": "warn",
    "@typescript-eslint/no-explicit-any": "error",
    "react/react-in-jsx-scope": "off"
  }
}

// .prettierrc
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

## Naming Conventions

### Rule 2: Follow Language-Specific Naming Conventions
Use consistent naming conventions appropriate for each language.

**Python:**
```python
# ✅ Good
class UserRepository:  # PascalCase for classes
    MAX_RETRY_COUNT = 3  # UPPER_SNAKE_CASE for constants
    
    def __init__(self, database_url: str):  # snake_case for methods and variables
        self._connection = None  # Leading underscore for private attributes
        self.database_url = database_url
    
    def get_user_by_id(self, user_id: str) -> Optional[User]:  # snake_case for methods
        """Retrieve user by ID."""
        return self._query_database(user_id)
    
    def _query_database(self, query: str) -> Any:  # Leading underscore for private methods
        """Internal database query method."""
        pass
```

**TypeScript/JavaScript:**
```typescript
// ✅ Good
const MAX_RETRY_COUNT = 3;  // UPPER_SNAKE_CASE for constants

interface UserRepository {  // PascalCase for interfaces and classes
  getUserById(userId: string): Promise<User>;  // camelCase for methods
}

class DatabaseUserRepository implements UserRepository {  // PascalCase for classes
  private connection: Connection;  // camelCase for properties
  
  constructor(private databaseUrl: string) {  // camelCase for parameters
    this.connection = createConnection(databaseUrl);
  }
  
  async getUserById(userId: string): Promise<User> {  // camelCase for methods
    return this.queryDatabase(userId);
  }
  
  private async queryDatabase(query: string): Promise<any> {  // camelCase for private methods
    // Implementation
  }
}
```

### Rule 3: Use Descriptive and Meaningful Names
Choose names that clearly describe the purpose and behavior. Avoid abbreviations unless they are widely understood.

**Example:**
```python
# ❌ Bad
def calc(u, p):
    return u * p * 0.9

# ✅ Good
def calculate_discounted_price(unit_price: float, quantity: int) -> float:
    """Calculate the total price with a 10% discount applied.
    
    Args:
        unit_price: Price per unit
        quantity: Number of units
        
    Returns:
        Total price after applying 10% discount
    """
    DISCOUNT_RATE = 0.9
    return unit_price * quantity * DISCOUNT_RATE
```

## Code Organization and File Structure

### Rule 4: Organize Code by Feature, Not by Type
Structure your codebase by feature/domain rather than by technical layer.

**Example:**
```
# ❌ Bad - Organized by type
src/
  controllers/
    user_controller.py
    order_controller.py
  models/
    user.py
    order.py
  services/
    user_service.py
    order_service.py

# ✅ Good - Organized by feature
src/
  users/
    __init__.py
    models.py
    service.py
    controller.py
    repository.py
  orders/
    __init__.py
    models.py
    service.py
    controller.py
    repository.py
  shared/
    database.py
    exceptions.py
```

### Rule 5: Keep Files Focused and Reasonably Sized
Each file should have a single, clear responsibility. Aim for files under 300-400 lines.

**Example:**
```python
# ✅ Good - user/service.py (focused on user business logic)
from typing import Optional
from .models import User, UserCreate
from .repository import UserRepository
from shared.exceptions import UserNotFoundError, DuplicateUserError

class UserService:
    """Service layer for user-related business logic."""
    
    def __init__(self, repository: UserRepository):
        self.repository = repository
    
    async def create_user(self, user_data: UserCreate) -> User:
        """Create a new user with validation."""
        existing = await self.repository.find_by_email(user_data.email)
        if existing:
            raise DuplicateUserError(f"User with email {user_data.email} already exists")
        
        return await self.repository.create(user_data)
    
    async def get_user(self, user_id: str) -> User:
        """Retrieve a user by ID."""
        user = await self.repository.find_by_id(user_id)
        if not user:
            raise UserNotFoundError(f"User {user_id} not found")
        return user
```

## Comment and Documentation Requirements

### Rule 6: Write Self-Documenting Code with Strategic Comments
Code should be self-explanatory through good naming and structure. Use comments to explain "why", not "what".

**Example:**
```python
# ❌ Bad - Comments explain what the code does
def process_order(order_id: str):
    # Get the order from database
    order = db.get_order(order_id)
    # Check if order is valid
    if order.status == "pending":
        # Update the status
        order.status = "processing"

# ✅ Good - Self-documenting with strategic comments
def process_order(order_id: str) -> Order:
    """Process a pending order and update its status.
    
    Args:
        order_id: Unique identifier for the order
        
    Returns:
        Updated order object
        
    Raises:
        OrderNotFoundError: If order doesn't exist
        InvalidOrderStateError: If order is not in pending state
    """
    order = get_order_or_raise(order_id)
    
    if not order.is_pending():
        raise InvalidOrderStateError(
            f"Order {order_id} cannot be processed in {order.status} state"
        )
    
    # We mark as processing before payment to prevent duplicate processing
    # in case of concurrent requests (see ticket #1234)
    order.mark_as_processing()
    
    return order
```

**Documentation strings:**
```python
# ✅ Good - Comprehensive docstring
def calculate_shipping_cost(
    weight_kg: float,
    destination: str,
    is_express: bool = False
) -> float:
    """Calculate shipping cost based on weight and destination.
    
    The cost is calculated using a base rate plus weight-based charges.
    Express shipping adds a 50% premium to the total cost.
    
    Args:
        weight_kg: Package weight in kilograms (must be positive)
        destination: ISO 3166-1 alpha-2 country code
        is_express: Whether to use express shipping (default: False)
        
    Returns:
        Shipping cost in USD
        
    Raises:
        ValueError: If weight is negative or destination code is invalid
        
    Examples:
        >>> calculate_shipping_cost(2.5, "US")
        15.50
        >>> calculate_shipping_cost(2.5, "US", is_express=True)
        23.25
    """
    if weight_kg < 0:
        raise ValueError("Weight must be positive")
    
    if not is_valid_country_code(destination):
        raise ValueError(f"Invalid country code: {destination}")
    
    base_rate = get_base_rate(destination)
    weight_charge = weight_kg * COST_PER_KG
    total = base_rate + weight_charge
    
    if is_express:
        total *= EXPRESS_MULTIPLIER
    
    return round(total, 2)
```

