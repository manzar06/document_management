Document Management System
===========================

Quick Start
-----------
1. Install the required packages:
   pip install -r requirements.txt

2. Run the application:
   python app.py

3. Open your browser and go to:
   http://localhost:5000

Default Admin Login
-------------------
Username: admin
Password: admin123

NOTE: Please change this password after your first login!


What This System Does
---------------------
This is a web-based document storage system. You can upload PDF and Word files,
organize them with categories and tags, search for documents, and download them
when needed. Users each have their own private document collection, and admins
can manage everything.

Main Features
-------------
- User accounts: Register and login to access your documents
- Upload files: Store PDF, DOC, and DOCX files up to 16MB
- Organize: Add categories and tags to keep things organized
- Search: Find documents by name or filter by category
- Download: Get your files whenever you need them
- Admin tools: Admins can manage users and view all documents


How to Use
----------
After logging in, you'll see your dashboard with all your documents. Use the
navigation bar at the top to:

- Dashboard: View all your uploaded documents
- Upload: Add new documents to the system
- Search: Find specific documents quickly
- Admin Panel: (Admins only) Manage users and system files

When uploading a document, you can optionally add:
- A description
- A category (creates new ones automatically if needed)
- Tags separated by commas


Technical Details
-----------------
Built with Flask, SQLite database, and standard web technologies. Files are
stored in the 'uploads' folder. The database file is created automatically
as 'documents.db' when you first run the app.


File Structure
--------------
app.py           - Main application file
requirements.txt - Python package dependencies
templates/       - HTML page templates
uploads/         - Stored document files (created automatically)
static/          - Static files directory

For questions or issues, check the code comments in app.py for more details.


