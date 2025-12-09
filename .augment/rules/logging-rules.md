# Logging Standards

## Log Levels and Usage

### Rule 1: Use Appropriate Log Levels
Use the correct log level for each message. Follow this hierarchy: DEBUG < INFO < WARNING < ERROR < CRITICAL.

**Log Level Guidelines:**

- **DEBUG**: Detailed diagnostic information for troubleshooting during development
- **INFO**: General informational messages about application flow and state
- **WARNING**: Indication of potential issues or deprecated features
- **ERROR**: Error events that might still allow the application to continue
- **CRITICAL**: Severe errors that may cause the application to abort

**Example - Python:**
```python
import logging
from typing import Optional

logger = logging.getLogger(__name__)

def process_payment(order_id: str, amount: float) -> bool:
    """Process a payment for an order."""
    
    # DEBUG: Detailed information for debugging
    logger.debug(f"Starting payment processing for order {order_id}, amount: ${amount}")
    
    try:
        # INFO: Normal application flow
        logger.info(f"Processing payment for order {order_id}")
        
        payment_method = get_payment_method(order_id)
        logger.debug(f"Payment method retrieved: {payment_method.type}")
        
        # WARNING: Potential issue but not critical
        if amount > 10000:
            logger.warning(
                f"Large payment amount detected for order {order_id}: ${amount}",
                extra={"order_id": order_id, "amount": amount}
            )
        
        result = payment_gateway.charge(payment_method, amount)
        
        if result.success:
            # INFO: Successful operation
            logger.info(
                f"Payment successful for order {order_id}",
                extra={
                    "order_id": order_id,
                    "amount": amount,
                    "transaction_id": result.transaction_id
                }
            )
            return True
        else:
            # ERROR: Operation failed but application continues
            logger.error(
                f"Payment failed for order {order_id}: {result.error_message}",
                extra={
                    "order_id": order_id,
                    "amount": amount,
                    "error_code": result.error_code
                }
            )
            return False
            
    except PaymentGatewayUnavailable as e:
        # CRITICAL: Service unavailable, major issue
        logger.critical(
            f"Payment gateway unavailable: {str(e)}",
            extra={"order_id": order_id, "service": "payment_gateway"},
            exc_info=True
        )
        raise
    except Exception as e:
        # ERROR: Unexpected error
        logger.error(
            f"Unexpected error processing payment for order {order_id}",
            extra={"order_id": order_id},
            exc_info=True
        )
        raise
```

**Example - TypeScript:**
```typescript
import { logger } from './logger';

async function processPayment(orderId: string, amount: number): Promise<boolean> {
  // DEBUG: Detailed diagnostic information
  logger.debug('Starting payment processing', { orderId, amount });
  
  try {
    // INFO: Normal flow
    logger.info('Processing payment', { orderId });
    
    const paymentMethod = await getPaymentMethod(orderId);
    logger.debug('Payment method retrieved', { type: paymentMethod.type });
    
    // WARNING: Potential issue
    if (amount > 10000) {
      logger.warn('Large payment amount detected', { orderId, amount });
    }
    
    const result = await paymentGateway.charge(paymentMethod, amount);
    
    if (result.success) {
      // INFO: Success
      logger.info('Payment successful', {
        orderId,
        amount,
        transactionId: result.transactionId,
      });
      return true;
    } else {
      // ERROR: Failed operation
      logger.error('Payment failed', {
        orderId,
        amount,
        errorCode: result.errorCode,
        errorMessage: result.errorMessage,
      });
      return false;
    }
  } catch (error) {
    // CRITICAL or ERROR depending on severity
    if (error instanceof PaymentGatewayUnavailable) {
      logger.critical('Payment gateway unavailable', {
        orderId,
        service: 'payment_gateway',
        error: error.message,
      });
    } else {
      logger.error('Unexpected error processing payment', {
        orderId,
        error: error instanceof Error ? error.message : String(error),
      });
    }
    throw error;
  }
}
```

## Structured Logging Format

### Rule 2: Use Structured Logging with Consistent Fields
Always use structured logging (JSON format) with consistent field names for easy parsing and analysis.

**Example - Python Configuration:**
```python
import logging
import json
from datetime import datetime
from typing import Any, Dict

class StructuredFormatter(logging.Formatter):
    """Custom formatter for structured JSON logging."""
    
    def format(self, record: logging.LogRecord) -> str:
        log_data: Dict[str, Any] = {
            "timestamp": datetime.utcnow().isoformat() + "Z",
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
        }
        
        # Add extra fields if present
        if hasattr(record, "extra"):
            log_data.update(record.extra)
        
        # Add exception info if present
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        
        # Add trace ID if present (for distributed tracing)
        if hasattr(record, "trace_id"):
            log_data["trace_id"] = record.trace_id
        
        return json.dumps(log_data)

# Configure logging
def setup_logging(level: str = "INFO"):
    """Set up structured logging configuration."""
    handler = logging.StreamHandler()
    handler.setFormatter(StructuredFormatter())
    
    logging.basicConfig(
        level=getattr(logging, level.upper()),
        handlers=[handler]
    )

# Usage
setup_logging("INFO")
logger = logging.getLogger(__name__)

logger.info(
    "User logged in",
    extra={
        "user_id": "usr_123",
        "ip_address": "192.168.1.1",
        "user_agent": "Mozilla/5.0...",
    }
)
```

**Example Output:**
```json
{
  "timestamp": "2024-01-15T10:30:45.123456Z",
  "level": "INFO",
  "logger": "app.auth",
  "message": "User logged in",
  "module": "auth",
  "function": "login",
  "line": 42,
  "user_id": "usr_123",
  "ip_address": "192.168.1.1",
  "user_agent": "Mozilla/5.0..."
}
```

## What to Log and What Not to Log

### Rule 3: Log Important Events but Never Log Sensitive Data
Log business-critical events and errors, but never log passwords, tokens, credit cards, or other sensitive information.

**Example:**
```python
# ❌ Bad - Logging sensitive data
logger.info(f"User login attempt: {username}, password: {password}")
logger.debug(f"API request with token: {api_token}")
logger.info(f"Processing payment for card: {credit_card_number}")

# ✅ Good - Logging without sensitive data
logger.info(
    "User login attempt",
    extra={
        "username": username,
        "ip_address": request.ip,
        "user_agent": request.headers.get("User-Agent")
    }
)

logger.debug(
    "API request authenticated",
    extra={
        "token_prefix": api_token[:8] + "...",  # Only log prefix
        "user_id": user_id,
        "endpoint": request.path
    }
)

logger.info(
    "Processing payment",
    extra={
        "order_id": order_id,
        "amount": amount,
        "card_last_four": credit_card_number[-4:],  # Only last 4 digits
        "card_type": card_type
    }
)
```

**What to Log:**
- Application startup and shutdown
- User authentication events (login, logout, failed attempts)
- Business transactions (orders, payments, transfers)
- External API calls and responses (without sensitive data)
- Database connection issues
- Configuration changes
- Performance metrics
- Error conditions and exceptions

**What NOT to Log:**
- Passwords (plain text or hashed)
- API keys, tokens, secrets
- Credit card numbers (except last 4 digits)
- Social security numbers
- Personal health information
- Session IDs
- Encryption keys
- Full request/response bodies containing sensitive data

## Log Aggregation and Monitoring

### Rule 4: Implement Centralized Logging and Monitoring
Use centralized logging systems and set up alerts for critical errors.

**Example - Python with Correlation IDs:**
```python
import uuid
from contextvars import ContextVar
from typing import Optional

# Context variable for request correlation ID
correlation_id_var: ContextVar[Optional[str]] = ContextVar("correlation_id", default=None)

class CorrelationIdFilter(logging.Filter):
    """Add correlation ID to all log records."""
    
    def filter(self, record: logging.LogRecord) -> bool:
        correlation_id = correlation_id_var.get()
        record.correlation_id = correlation_id or "no-correlation-id"
        return True

# Middleware to set correlation ID
async def correlation_id_middleware(request: Request, call_next):
    """Middleware to add correlation ID to each request."""
    correlation_id = request.headers.get("X-Correlation-ID") or str(uuid.uuid4())
    correlation_id_var.set(correlation_id)
    
    response = await call_next(request)
    response.headers["X-Correlation-ID"] = correlation_id
    
    return response

# Add filter to logger
logger = logging.getLogger(__name__)
logger.addFilter(CorrelationIdFilter())

# Now all logs will include correlation_id
logger.info("Processing request")  # Will include correlation_id in structured output
```

### Rule 5: Configure Log Rotation and Retention
Implement log rotation to prevent disk space issues and define retention policies.

**Example - Python:**
```python
from logging.handlers import RotatingFileHandler, TimedRotatingFileHandler
import logging

# Size-based rotation
size_handler = RotatingFileHandler(
    filename="app.log",
    maxBytes=10 * 1024 * 1024,  # 10 MB
    backupCount=5,  # Keep 5 backup files
    encoding="utf-8"
)

# Time-based rotation
time_handler = TimedRotatingFileHandler(
    filename="app.log",
    when="midnight",  # Rotate at midnight
    interval=1,  # Every day
    backupCount=30,  # Keep 30 days of logs
    encoding="utf-8"
)

logger = logging.getLogger(__name__)
logger.addHandler(size_handler)
logger.addHandler(time_handler)
```

**Example - Docker/Kubernetes:**
```yaml
# docker-compose.yml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

