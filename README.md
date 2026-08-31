# Vehicle Tracking System

A web-based vehicle tracking system built with Django that allows users to manage vehicles, track their locations, and access bus/vehicle information through a simple web interface.

## Overview

The Vehicle Tracking System is designed to provide a centralized platform for managing and monitoring vehicles.

The application includes user authentication, vehicle information management, location tracking, service-provider functionality, and an interactive map-based interface.

## Key Features

- User registration and authentication
- Secure login and logout
- Vehicle registration and management
- Vehicle number and information management
- Location-based vehicle tracking
- Interactive map interface
- Bus information management
- Service provider functionality
- Automated email confirmation
- Admin interface for managing application data
- Database-backed vehicle and user information

## Tech Stack

### Backend
- Python
- Django
- SQLite

### Frontend
- HTML
- CSS
- JavaScript

### APIs / Services
- Map-based location services
- Email service

### Development Tools
- Git
- GitHub
- Virtual Environment

## Project Structure

```text
vehicle-tracking/
│
├── Track_project/
│   │
│   ├── authentication/
│   │   ├── migrations/
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── tests.py
│   │   ├── tokens.py
│   │   ├── urls.py
│   │   └── views.py
│   │
│   ├── python_stress/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   │
│   ├── static/
│   ├── templates/
│   ├── manage.py
│   └── requirements.txt
│
├── .gitignore
└── README.md
