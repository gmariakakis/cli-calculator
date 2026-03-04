# CLI Calculator

A simple command-line calculator supporting basic arithmetic operations.

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd cli-calculator

# Install dependencies
pip install -r requirements.txt

# Optional: install as a package
pip install -e .
```

## Usage

```bash
python -m src <operation> <a> <b>
```

### Examples

```bash
python -m src add 5 3        # 8
python -m src subtract 10 4  # 6
python -m src multiply 6 7   # 42
python -m src divide 15 3    # 5.0
```

## Supported Operations

| Command    | Description        | Example                     |
|------------|--------------------|-----------------------------|
| `add`      | Add two numbers    | `python -m src add 5 3`     |
| `subtract` | Subtract b from a  | `python -m src subtract 9 4`|
| `multiply` | Multiply two numbers | `python -m src multiply 3 4`|
| `divide`   | Divide a by b      | `python -m src divide 10 2` |

## Error Handling

- **Division by zero**: raises an error with the message `Cannot divide by zero`
- **Invalid arguments**: argparse will display usage help if arguments are missing or malformed

## Development & Testing

```bash
# Install test dependencies
pip install -r requirements.txt

# Run tests
pytest

# Run tests with verbose output
pytest -v
```
