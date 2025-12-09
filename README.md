# NTP33 - Production Ready Web Application

A Flask-based web application for audit, VAPT, HR, and GRC dashboards.

## Features

- User authentication and authorization
- Multiple dashboard views (Admin, HR, Audit, VAPT, GRC)
- Secure file uploads
- Email notifications
- Activity logging
- Session management

## Quick Start

### Local Development

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the application:**
   ```bash
   python app.py
   ```

3. **Access the application:**
   - Open your browser and go to: `http://localhost:5000`

### Production Deployment

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for detailed step-by-step instructions on deploying to free hosting platforms.

**Recommended platforms:**
- **Render.com** - Easiest setup, free PostgreSQL database
- **Railway.app** - Modern interface, auto-deploy
- **Fly.io** - Global edge network
- **PythonAnywhere** - Simple, beginner-friendly

## Environment Variables

For production, configure these environment variables:

- `SECRET_KEY` - Flask secret key (generate a secure random string)
- `FLASK_ENV` - Set to `production`
- `FLASK_DEBUG` - Set to `False`
- `DATABASE_URL` - PostgreSQL connection string (for production)
- `SESSION_COOKIE_SECURE` - Set to `True` (for HTTPS)
- `USE_HTTPS` - Set to `True` (for HTTPS)
- `MAIL_SERVER` - SMTP server (default: smtp.gmail.com)
- `MAIL_PORT` - SMTP port (default: 587)
- `MAIL_USERNAME` - Email username
- `MAIL_PASSWORD` - Email password (use App Password for Gmail)
- `MAIL_DEFAULT_SENDER` - Default sender email

## Project Structure

```
NTP33/
├── app.py                          # Main application file
├── requirements.txt                # Python dependencies
├── Procfile                       # Production server configuration
├── .gitignore                     # Git ignore rules
├── DEPLOYMENT_GUIDE.md            # Complete deployment guide
├── Admin_Dashboard_Files/         # Admin dashboard modules
├── Audit_Dashboard_Files/         # Audit dashboard modules
├── GRC_Dashboard_Files/           # GRC dashboard modules
├── HR_Dashboard_Files/            # HR dashboard modules
├── VAPT_Dashboard_Files/          # VAPT dashboard modules
├── static/                        # Static files (CSS, JS, images)
├── templates/                     # HTML templates
└── instance/                      # Database files (SQLite - development)
```

## Security Features

- Password strength validation
- CSRF protection
- Rate limiting
- Secure session management
- File upload validation
- SQL injection prevention
- XSS protection
- Encrypted sensitive data

## Requirements

- Python 3.8+
- Flask 3.0+
- PostgreSQL (for production) or SQLite (for development)

## License

[Your License Here]

## Support

For deployment help, refer to [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)

