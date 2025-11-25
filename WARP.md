# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Computer Store is a Django 5.2 web application for a computer repair and services business ("Dien tu Xanh"). The platform allows customers to book services, view service details, leave reviews, and earn loyalty points. It supports both Vietnamese and English languages.

## Architecture

### Django Apps

The project is organized into the following Django apps:

- **accounts**: Custom user authentication and management with role-based access control (admin, staff, customer)
- **services**: Service catalog, categories, and customer reviews with rating system
- **bookings**: Service booking system with status tracking
- **tips**: Information/tips content for customers
- **chat**: Chat functionality (minimal setup)

### Key Models & Relationships

```
CustomUser (extends AbstractUser)
├── phone, address, user_type (admin/staff/customer)
└── Relations: Bookings, ServiceReviews

Service
├── ServiceCategory (ForeignKey)
├── price, duration, image, is_featured
├── average_rating, review_count (auto-updated)
└── Relations: Bookings, ServiceReviews

ServiceReview
├── service, customer (ForeignKey)
├── rating, review text

Booking
├── customer, service (ForeignKey)
├── booking_date, status (pending/confirmed/completed/cancelled)
├── points_awarded tracking
└── Custom permission: manage_booking
```

### URL Structure

- `/` - Homepage
- `/admin/` - Django admin panel
- `/services/` - Service listing, detail, search
- `/accounts/` - Authentication (login, signup, password reset)
- `/bookings/` - Booking management
- `/tips/` - Tips content
- `/chat/` - Chat functionality

### Template Organization

- `templates/` - All templates, organized by app subdirectories
- Uses Django's template language with custom template tags

## Common Development Commands

### Setup & Installation

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python3 manage.py migrate

# Create superuser for admin access
python3 manage.py createsuperuser
```

### Running the Development Server

```bash
python3 manage.py runserver
# Access at http://localhost:8000
```

### Database & Migrations

```bash
# Create new migration after model changes
python3 manage.py makemigrations

# Apply migrations
python3 manage.py migrate [app_name]

# Check migration status
python3 manage.py showmigrations
```

### Testing

```bash
# Run all tests
python3 manage.py test

# Run tests for a specific app
python3 manage.py test accounts
python3 manage.py test services
python3 manage.py test bookings

# Run a specific test class
python3 manage.py test accounts.tests.test_views.TestClassName

# Run a single test method
python3 manage.py test accounts.tests.test_views.TestClassName.test_method_name

# Run tests with verbosity and keep test database
python3 manage.py test --verbosity=2 --keepdb
```

Test files are located in `{app}/tests/` directories across each Django app.

### Admin Interface

```bash
# Access Django admin at /admin/ with superuser credentials
# Add/manage users, services, bookings, reviews through the admin interface
```

### Translations (i18n)

```bash
# Collect messages to translate
python3 manage.py makemessages -l vi
python3 manage.py makemessages -l en

# Compile translations
python3 manage.py compilemessages
```

The project is configured for Vietnamese (vi) and English (en) with Vietnamese as default.

### Static Files

```bash
# Collect static files for production
python3 manage.py collectstatic --noinput

# The project uses WhiteNoise middleware for serving static files
```

## Key Settings & Configuration

- **Settings Module**: `computer_store/settings.py`
- **Custom User Model**: `accounts.CustomUser` (use instead of default User)
- **Languages**: Vietnamese (default) and English
- **Timezone**: Asia/Ho_Chi_Minh
- **Database**: SQLite (db.sqlite3) by default
- **Static Files**: Served by WhiteNoise in production (compressed manifest storage)
- **Media Files**: Uploaded to `media/` directory (services images, etc.)

## Important Implementation Details

### Custom User Types

The CustomUser model implements role-based access control via the `user_type` field:
- `admin`: Full administrative access
- `staff`: Staff member with service management permissions
- `customer`: Regular customer accounts

Use decorators like `@login_required` and custom decorators (`admin_required`, `staff_required`) to protect views.

### Service Ratings & Reviews

Service ratings are automatically updated when reviews are added/modified via the `update_rating()` method. The `average_rating` and `review_count` fields on the Service model track aggregated data.

### Booking Status Workflow

Bookings follow this status flow: `pending` → `confirmed` → `completed` or `cancelled`. Use the booking's `is_upcoming()` method to check if a booking is in the future and active.

### Loyalty Points System

The booking model tracks `points_awarded` and `points_awarded_date` for customer loyalty rewards. This is managed through the admin interface or custom views.

### Internationalization

The project uses Django's i18n framework. Template strings should be marked with `{% trans %}` or `{% blocktrans %}` tags. Python strings should use `gettext()` from `django.utils.translation`.

## Dependencies

- **Django 5.2**: Web framework
- **Pillow**: Image handling for service images
- **gunicorn**: Production WSGI server
- **WhiteNoise**: Static file serving in production
- **coverage**: Test coverage reporting

See `requirements.txt` for the complete list with versions.

## Deployment

The project includes a `Procfile` for Heroku deployment with gunicorn. Python 3.13.3 is specified in `runtime.txt`. Use WhiteNoise for static file compression in production.
