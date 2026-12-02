# Flask Calculator

A small web-based calculator built with **Python and Flask**. Users enter two numbers, choose an arithmetic operation, and submit the form to display the result.

## Features

- Addition
- Subtraction
- Multiplication
- Division
- Basic invalid-number handling
- Division-by-zero handling
- Reset form control

## Tech stack

- Python 3
- Flask
- HTML forms

## Getting started

1. Install Python 3.
2. Clone the repository:

   ```bash
   git clone https://github.com/Cody-Abhi/Create-Calculator-using-f-as.git
   cd Create-Calculator-using-f-as
   ```

3. Install Flask:

   ```bash
   python -m pip install Flask
   ```

4. Arrange the HTML file in Flask's expected template directory:

   ```text
   project/
   ├── calculator.py
   └── templates/
       └── calculator.html
   ```

   The current source calls `render_template("calculator.html")`, so Flask must be able to find the file inside `templates/`. The HTML also references `DAY4.css`; add that stylesheet beside the template or remove the link if no stylesheet is available.

5. Run the application:

   ```bash
   python calculator.py
   ```

6. Open the local address printed by Flask (normally http://127.0.0.1:5000).

## How it works

The form sends a POST request to the `/` route. Flask reads `num1`, `num2`, and `operation`, calculates the selected operation, and passes the result back to the template.

## Current limitations

- The repository is a basic learning project, not a production calculator.
- The HTML template and referenced CSS need to be placed/provided as described above for the app to render correctly.
- The development server currently uses Flask's debug mode. Do not expose it to the public internet.

## Contributing

Suggestions and beginner-friendly improvements are welcome. Please open an issue or submit a pull request.

## License

No license file is currently included. Contact the repository owner before reusing this project.
