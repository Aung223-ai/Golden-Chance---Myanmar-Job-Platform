# Golden Chance - Myanmar Job Platform

Phase 1: Mobile-first web application with Django backend and Bootstrap frontend.

## Features

- **Role-Based Access Control (RBAC)**
  - Owner (Bluemark / Super Admin)
  - Manager
  - Job Provider (Company)
  - Job Seeker (Employee)
  - Creator (disabled by default)

- **Blue Mark System**
  - Company: 500,000 MMK deposit + 20,000 MMK every 6 months
  - Job Seeker: 100,000 MMK deposit

- **Mobile-First Design**
  - Bootstrap 5
  - Bottom navigation for mobile
  - One-hand usage friendly
  - Myanmar language UI

## Setup

1. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create `.env` file:
```
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

4. Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

5. Create superuser (Owner):
```bash
python manage.py createsuperuser
```

6. Run development server:
```bash
python manage.py runserver
```

## Project Structure

```
goldenchance/
├── accounts/          # User, Role, Profile models
├── jobs/              # Job posting system (Phase 1 placeholder)
├── payments/         # Payment system (Phase 1 placeholder)
├── todos/            # Todo list feature (Phase 1 placeholder)
├── core/             # Core views and dashboard
└── templates/        # Mobile-first Bootstrap templates
```

## Next Steps

- Implement Job models and views
- Implement Todo list feature
- Implement Payment system
- Add RBAC decorators and mixins
- Create management commands for initial data
