# Workforce Visibility Portal

A Python Flask-based web application for tracking real-time workforce engagement, staffing, and deployment data.

## 🎯 Features

- **Real-time Dashboard** - View total staff, available resources, deployed personnel, and planned rollouts
- **Advanced Filtering** - Filter by portfolio, customer, status, or search by name/skills
- **Staff Overview** - Individual cards showing detailed information for each team member
- **Deployment Timeline** - Visual timeline of upcoming planned rollouts
- **Bandwidth Tracking** - Monitor available capacity and unutilized resources
- **Responsive Design** - Works on desktop, tablet, and mobile devices

## 🚀 Quick Start (3 Simple Steps)

### For Windows Users:

1. **Double-click:** `INSTALL.bat` (installs Python packages)
2. **Double-click:** `RUN.bat` (starts the portal)
3. **Open browser to:** http://localhost:5000

### For Mac/Linux Users:

```bash
# Step 1: Install dependencies
pip install -r requirements.txt

# Step 2: Run the portal
python app.py

# Step 3: Open browser
# Go to: http://localhost:5000
```

## 📋 Requirements

- Python 3.7 or higher
- Flask 3.0.0
- Modern web browser

## 📖 Documentation

- **INSTALLATION_GUIDE.md** - Complete step-by-step installation instructions
- **QUICK_START.txt** - Fast reference guide
- **API Documentation** - See below

## 🔧 Configuration

### Updating Employee Data

Edit the `WORKFORCE_DATA` list in `app.py`:

```python
WORKFORCE_DATA = [
    {
        "id": 1,
        "name": "Employee Name",
        "status": "available",  # available, deployed, or planned
        "bandwidth": 100,  # 0-100 percentage
        "skills": ["Skill1", "Skill2"],
        "customer": None,  # or "Customer Name"
        "position": "Job Title",
        "portfolio": "Portfolio Name",
        "hiringManager": "Manager Name",
        "hclLeader": "Leader Name",
        "startDate": None,  # or "2026-03-15"
        "plannedRollout": None,  # or "2026-04-01"
        "isTransition": False
    }
]
```

### Connecting to a Database

Replace the `WORKFORCE_DATA` list with database queries:

```python
from flask_sqlalchemy import SQLAlchemy

app.config['SQLALCHEMY_DATABASE_URI'] = 'your_database_url'
db = SQLAlchemy(app)
```

## 🌐 API Endpoints

### GET /api/workforce
Get all workforce data with optional filters

**Query Parameters:**
- `portfolio` - Filter by portfolio
- `customer` - Filter by customer
- `status` - Filter by status (available, deployed, planned)
- `search` - Search by name or skills

**Example:**
```
GET /api/workforce?status=available&portfolio=Technology
```

### GET /api/stats
Get dashboard statistics

**Response:**
```json
{
  "total": 12,
  "available": 5,
  "deployed": 6,
  "planned": 1,
  "transitions": 2,
  "unutilizedBandwidth": 45
}
```

### GET /api/filters
Get unique values for all filters

**Response:**
```json
{
  "portfolios": ["Technology", "Healthcare", "Finance"],
  "customers": ["Acme Corp", "TechStart Inc"],
  "positions": ["Developer", "Designer", "Manager"]
}
```

## 📁 Project Structure

```
workforce-visibility-portal/
├── app.py                      # Main Flask application
├── requirements.txt            # Python dependencies
├── INSTALL.bat                 # Windows installer
├── RUN.bat                     # Windows runner
├── OPEN_PORTAL.bat            # Opens browser
├── INSTALLATION_GUIDE.md      # Detailed guide
├── README.md                  # This file
├── templates/
│   └── index.html             # HTML template
└── static/
    ├── css/
    │   └── style.css          # Styling
    └── js/
        └── app.js             # Frontend JavaScript
```

## 🔐 Security Notes

- This is a development server - not for production use
- For production, use a WSGI server like Gunicorn
- Add authentication before deploying to production
- Use environment variables for sensitive configuration

## 🚀 Production Deployment

### Using Gunicorn (Linux/Mac):

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Using Waitress (Windows):

```bash
pip install waitress
waitress-serve --port=5000 app:app
```

## 🤝 Contributing

To add new features:

1. Edit `app.py` for backend changes
2. Edit `templates/index.html` for HTML structure
3. Edit `static/css/style.css` for styling
4. Edit `static/js/app.js` for frontend logic

## 📞 Support

For issues or questions:
1. Check INSTALLATION_GUIDE.md
2. Review the Troubleshooting section
3. Verify Python and Flask are properly installed

## 📄 License

This project is provided as-is for internal company use.

## 🎉 Acknowledgments

Built with Flask, vanilla JavaScript, and modern CSS.

---

**Ready to get started? Run `INSTALL.bat` and then `RUN.bat`!**
