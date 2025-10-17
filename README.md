# Flask Classicmodels Demo

A small Flask web app using MySQL and the classicmodels sample database. The app lists all product lines and shows all products in each product line (master-detail pattern).

## Features
- List all product lines
- View all products in a selected product line
- Add new employees
- Uses MySQL database (`classicmodels`)

## Setup

### 1. Install dependencies
```
pip install -r requirements.txt
```

### 2. Set up the database
1. Make sure MySQL is running on localhost.
2. Copy SQL dump file `classicmodels.sql` to the SQL field in phpMyAdmin on your local server.
3. Run the sql script to create the database and import data.

This will create the `classicmodels` database and import all tables/data from `classicmodels.sql`.

### 3. Run the app
```
python app.py
```
or

```
py app.py
```
The app will be available at [http://localhost:5000](http://localhost:5000)

## File Structure
- `app.py` - Main Flask app
- `classicmodels.sql` - SQL dump for classicmodels
- `requirements.txt` - Python dependencies
- `templates/` - HTML templates

## Notes
- Default MySQL user is `root` with no password. Change in `app.py` if needed.
