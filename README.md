# hello-world

A Django web application with a modern landing page.

## Getting Started

Follow these instructions to set up and run the landing page for testing.

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd hello-world
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run database migrations:
   ```bash
   python manage.py migrate
   ```

### Running the Development Server

1. Start the Django development server:
   ```bash
   python manage.py runserver
   ```

2. Open your web browser and navigate to:
   ```
   http://127.0.0.1:8000/
   ```

The landing page should now be visible in your browser.

### Development

- The landing page is located in the `landing` app
- Templates can be found in `landing/templates/landing/`
- To stop the server, press `Ctrl+C` in the terminal

### Troubleshooting

- If you encounter port conflicts, you can specify a different port:
  ```bash
  python manage.py runserver 8080
  ```
  Then access the page at `http://127.0.0.1:8080/`
