# AI Text Humanizer

A Django REST API service that converts AI-generated text into more human-like content using the Undetectable.AI API. The platform provides AI detection and text humanization services with user management, subscription-based access control, and comprehensive analytics.

## 🚀 Features

- **AI Text Detection**: Analyze text to determine AI generation probability
- **Text Humanization**: Transform AI-generated content to appear more human-written
- **User Management**: Custom user system with role-based permissions
- **Subscription System**: Multiple pricing tiers with word limits and Stripe integration
- **Analytics Dashboard**: Track usage, user activities, and service performance
- **Admin Panel**: Django admin interface with customizable settings
- **API Documentation**: Auto-generated Swagger/OpenAPI documentation

## 🏗️ Architecture

### System Overview

```mermaid
graph TB
    Client[Frontend Client] --> API[Django REST API]
    API --> Auth[Authentication Layer]
    API --> Main[Main Service]
    API --> Payment[Payment Service]
    API --> Dashboard[Dashboard Service]
    
    Main --> AI[Undetectable.AI API]
    Payment --> Stripe[Stripe API]
    
    API --> DB[(PostgreSQL Database)]
    API --> Redis[(Redis Cache)]
    
    Celery[Celery Worker] --> Redis
    Celery --> AI
    
    Admin[Admin Panel] --> API
```

### Core Apps Architecture

```
humanize_ai_server/
├── accounts/          # User Management & Authentication
│   ├── models.py      # CustomUser, UserLevel
│   ├── views.py       # Registration, Login, Profile
│   └── serializers.py # User data serialization
│
├── main/              # Core Business Logic
│   ├── models.py      # TextHumanization, UserActivity
│   ├── views.py       # AI Detection, Humanization APIs
│   └── tasks.py       # Async processing tasks
│
├── payments/          # Subscription & Billing
│   ├── models.py      # Plan, Subscription
│   ├── views.py       # Stripe integration
│   └── utils.py       # Payment calculations
│
├── dashboard/         # Analytics & Admin
│   ├── models.py      # Analytics models
│   ├── views.py       # Reports, user management
│   └── utils.py       # Permission helpers
│
├── settings/          # Configuration Management
│   ├── models.py      # API keys, settings
│   └── views.py       # Settings CRUD
│
└── ai_function/       # External AI Integration
    └── humanizetion.py # Undetectable.AI wrapper
```

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Auth
    participant Main
    participant AI as Undetectable.AI
    participant DB
    participant Celery

    User->>API: POST /api/v1/main/humanize/
    API->>Auth: Validate JWT Token
    Auth-->>API: User authenticated
    
    API->>Main: Process humanization request
    Main->>DB: Check subscription limits
    DB-->>Main: Subscription valid
    
    Main->>Celery: Queue humanization task
    Celery->>AI: Send text to Undetectable.AI
    AI-->>Celery: Return humanized text
    
    Celery->>DB: Store result
    Celery-->>Main: Task completed
    Main-->>API: Return humanized text
    API-->>User: JSON response with result
```

### Database Schema

```mermaid
erDiagram
    CustomUser {
        id int PK
        username string
        email string
        role enum
        created_at datetime
    }
    
    Plan {
        id int PK
        name string
        price decimal
        word_limit int
        duration enum
        features json
    }
    
    Subscription {
        id int PK
        user_id int FK
        plan_id int FK
        status enum
        remaining_words int
        start_date datetime
        end_date datetime
    }
    
    TextHumanization {
        id int PK
        user_id int FK
        original_text text
        humanized_text text
        ai_detection float
        word_count int
        success boolean
        created_at datetime
    }
    
    UserActivity {
        id int PK
        user_id int FK
        activity_type enum
        status enum
        timestamp datetime
    }
    
    CustomUser ||--o{ Subscription : has
    Plan ||--o{ Subscription : defines
    CustomUser ||--o{ TextHumanization : creates
    CustomUser ||--o{ UserActivity : generates
```

### Core Apps
- **`accounts/`**: User authentication, custom user model, and profile management
- **`main/`**: Core text processing functionality (humanization, AI detection)
- **`payments/`**: Subscription plans, Stripe integration, and billing
- **`dashboard/`**: Analytics, user activity tracking, and admin utilities
- **`settings/`**: Application configuration and external API keys management
- **`ai_function/`**: Integration with Undetectable.AI API services

### Key Models
- **CustomUser**: Extended Django user with role-based permissions
- **TextHumanization**: Stores humanization requests and results
- **Subscription**: Manages user subscriptions and word limits
- **Plan**: Defines subscription tiers and features
- **UserActivity**: Tracks all user actions for analytics

## 🛠️ Technology Stack

- **Backend**: Django 5.2.4 + Django REST Framework
- **Database**: PostgreSQL with psycopg2
- **Task Queue**: Celery with Redis broker
- **Authentication**: JWT tokens via SimpleJWT
- **Payments**: Stripe integration
- **Email**: Brevo/Gmail SMTP support
- **API Docs**: drf-yasg (Swagger/OpenAPI)
- **Deployment**: Docker + Docker Compose

## 📋 Prerequisites

- Python 3.11+
- PostgreSQL 13+
- Redis (for Celery)
- Docker & Docker Compose (optional)

## 🚀 Quick Start

### Local Development

1. **Clone and setup**:
   ```bash
   git clone <repository-url>
   cd humanize_ai_server
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Environment Configuration**:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration:
   # - UNDETECTABLE_AI_API_KEY=your_api_key
   # - STRIPE_SECRET_KEY=your_stripe_key
   # - EMAIL_HOST_USER=your_email
   # - CELERY_BROKER_URL=redis://localhost:6379/0
   ```

3. **Database Setup**:
   ```bash
   # Create PostgreSQL database
   createdb humanize_ai_db
   
   # Run migrations
   python manage.py migrate
   python manage.py createsuperuser
   ```

4. **Run Services**:
   ```bash
   # Start PostgreSQL (if not running as service)
   sudo systemctl start postgresql
   
   # Start Redis (required for Celery)
   redis-server
   
   # Start Celery worker (separate terminal)
   celery -A humanize_ai_server worker -l info
   
   # Start Django server
   python manage.py runserver
   ```

### Docker Deployment

```bash
# Full stack with PostgreSQL
docker-compose up -d

# Or use the production configuration
docker-compose -f docker-compose.prod.yml up -d
```

**Docker Services Included**:
- Django Web Application
- PostgreSQL Database
- Redis Cache & Message Broker
- Celery Worker (optional)

## 📚 API Endpoints

### API Flow Chart

```mermaid
graph LR
    A[Client Request] --> B{Authentication Required?}
    B -->|Yes| C[JWT Token Validation]
    B -->|No| D[Public Endpoint]
    
    C --> E{Valid Token?}
    E -->|No| F[401 Unauthorized]
    E -->|Yes| G{Permission Check}
    
    G -->|Allowed| H[Process Request]
    G -->|Denied| I[403 Forbidden]
    
    H --> J{Subscription Required?}
    J -->|Yes| K[Check Word Limits]
    J -->|No| L[Execute Service]
    
    K --> M{Within Limits?}
    M -->|No| N[400 Limit Exceeded]
    M -->|Yes| L
    
    L --> O[Return Response]
    D --> O
```

### Endpoint Categories

#### Authentication Endpoints
- `POST /api/v1/accounts/register/` - User registration
- `POST /api/v1/accounts/login/` - Login and get JWT tokens
- `POST /api/v1/accounts/refresh/` - Refresh JWT token
- `POST /api/v1/accounts/logout/` - Logout and blacklist token

#### Core AI Services
- `POST /api/v1/main/detect-ai/` - Analyze text for AI detection
- `POST /api/v1/main/humanize/` - Humanize AI-generated text
- `GET /api/v1/main/history/` - User's humanization history
- `POST /api/v1/main/feedback/` - Submit feedback on results

#### Subscription Management
- `GET /api/v1/payments/plans/` - Available subscription plans
- `POST /api/v1/payments/subscribe/` - Create subscription via Stripe
- `GET /api/v1/payments/subscription-status/` - Current subscription info
- `POST /api/v1/payments/cancel/` - Cancel subscription

#### Admin & Analytics
- `GET /api/v1/dashboard/analytics/` - Usage analytics (admin only)
- `GET /api/v1/dashboard/users/` - User management (admin only)
- `GET /api/v1/dashboard/activities/` - User activity logs
- `PUT /api/v1/settings/config/` - Update system settings

### Request/Response Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Gateway
    participant S as Service Layer
    participant D as Database
    participant E as External API

    C->>A: HTTP Request
    A->>A: Validate JWT
    A->>A: Check Permissions
    A->>S: Process Request
    
    alt Subscription Check Required
        S->>D: Check Word Limits
        D-->>S: Subscription Status
    end
    
    alt External API Call
        S->>E: API Request
        E-->>S: API Response
    end
    
    S->>D: Store/Retrieve Data
    D-->>S: Data Response
    S-->>A: Service Response
    A-->>C: HTTP Response
```

**API Documentation**: Visit `/swagger/` or `/redoc/` for interactive API docs

## 🔧 Configuration

### Key Settings

1. **External APIs**: Configure in `settings/models.py`:
   - Undetectable.AI API credentials
   - Email service providers (Brevo/Gmail)
   - Stripe payment keys

2. **User Roles**: Defined in `accounts/models.py`:
   - `admin`: Full system access
   - `sub_admin`: Limited admin privileges
   - `subscription_editor`: Manage subscriptions
   - `user`: Standard user access

3. **Word Limits**: Configured per subscription plan:
   - Free users: 250-10,000 words per request
   - Premium plans: Higher limits based on subscription

### Environment Variables

```bash
# Core Django
DEBUG=True
SECRET_KEY=your-secret-key
BASE_URL=http://localhost:8000

# Database
DATABASE_URL=postgresql://username:password@localhost:5432/humanize_ai_db
DB_NAME=humanize_ai_db
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432

# External Services
UNDETECTABLE_AI_API_KEY=your_key
STRIPE_SECRET_KEY=your_stripe_key
STRIPE_PUBLISHABLE_KEY=your_stripe_pub_key

# Email
EMAIL_PROVIDER=brevo  # or gmail
BREVO_EMAIL_HOST=smtp-relay.brevo.com
BREVO_EMAIL_HOST_USER=your_email

# Celery
CELERY_BROKER_URL=redis://localhost:6379/0
```

## 🧪 Testing

```bash
# Run all tests
python manage.py test

# Run specific app tests
python manage.py test accounts
python manage.py test main
```

## 📈 Monitoring & Analytics

The dashboard app provides:
- User activity tracking
- API usage statistics
- Subscription analytics
- System health monitoring

Access admin panel at `/admin/` with superuser credentials.

## 🔒 Security Features

- JWT token authentication
- Role-based access control
- Rate limiting via subscription tiers
- Input validation and sanitization
- CORS configuration for frontend integration

## 🚢 Deployment Architecture

### Development Environment

```mermaid
graph TB
    Dev[Developer Machine] --> Django[Django Dev Server :8000]
    Django --> PostgreSQL[(PostgreSQL Database)]
    Django --> RedisLocal[(Redis Local)]
    
    CeleryDev[Celery Worker] --> RedisLocal
    CeleryDev --> UndetectableAI[Undetectable.AI API]
    
    Django --> UndetectableAI
    Django --> StripeTest[Stripe Test API]
```

### Production Deployment

```mermaid
graph TB
    Internet[Internet] --> LB[Load Balancer]
    LB --> App1[Django App Instance 1]
    LB --> App2[Django App Instance 2]
    LB --> App3[Django App Instance N]
    
    App1 --> DB[(PostgreSQL Database)]
    App2 --> DB
    App3 --> DB
    
    App1 --> RedisCluster[(Redis Cluster)]
    App2 --> RedisCluster
    App3 --> RedisCluster
    
    CeleryWorkers[Celery Workers] --> RedisCluster
    CeleryWorkers --> UndetectableAI[Undetectable.AI API]
    CeleryWorkers --> DB
    
    App1 --> CDN[CDN for Static Files]
    App2 --> CDN
    App3 --> CDN
    
    App1 --> StripeAPI[Stripe Live API]
    App2 --> StripeAPI
    App3 --> StripeAPI
```

### Docker Container Architecture

```mermaid
graph LR
    DockerCompose[docker-compose.yml] --> WebContainer[Web Container]
    DockerCompose --> RedisContainer[Redis Container]
    DockerCompose --> CeleryContainer[Celery Container]
    DockerCompose --> DBContainer[Database Container]
    
    WebContainer --> Volume[Shared Volume]
    CeleryContainer --> Volume
    
    WebContainer --> Network[Docker Network]
    RedisContainer --> Network
    CeleryContainer --> Network
    DBContainer --> Network
```

### Deployment Notes

1. **Production Settings**:
   - Set `DEBUG=False`
   - Configure proper database (PostgreSQL recommended)
   - Use environment variables for secrets
   - Set up proper static file serving

2. **Scaling Considerations**:
   - Redis cluster for Celery in production
   - Database connection pooling
   - Load balancer for multiple instances
   - CDN for static assets

3. **Container Orchestration**:
   ```bash
   # Production deployment with Docker
   docker-compose -f docker-compose.prod.yml up -d
   
   # Scale web instances
   docker-compose up --scale web=3
   
   # Monitor containers
   docker-compose logs -f
   ```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions, contact: masipulislam@gmail.com
