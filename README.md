# ☕ Coffee Rating Application

## About
The Coffee Rating Application is a web-based voting system where users can vote for their favourite coffee. The application stores votes in an SQLite database and automatically displays coffees according to their vote counts.

## Technologies Used
- Python
- Flask
- HTML
- CSS
- JavaScript
- SQLite

## Features
- Displays a list of five coffees.
- Allows users to vote for their favourite coffee.
- Updates vote counts in the database.
- Automatically sorts coffees based on votes.
- Highlights the highest-voted coffee.
- Returns a 404 error for unknown coffee items.
- Preserves votes after server restart.

## Project Structure

```text
coffee-rating-app/
│
├── app.py
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── README.md
```

## Setup and Installation

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

2. Open the project folder.

3. Install Flask:

```bash
pip install flask
```

4. Run the application:

```bash
python app.py
```

5. Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Database
SQLite is used to store coffee names and vote counts. The database is automatically created when the application starts.

## Screenshot

Add your application screenshot here after uploading it to the repository.

## Author
Nida Ruheen