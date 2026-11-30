Random Identity Generator API
============

Random Identity Generator creates fictional test profiles with realistic names, usernames, email addresses, phone numbers, and gender attributes. Paid plans add batch generation, birthdates, company details, and AI-generated avatars. For test data, demos and mock-ups only.


[![PyPI version](https://img.shields.io/pypi/v/apiverve-randomidentitygenerator.svg)](https://pypi.org/project/apiverve-randomidentitygenerator/)

This is a Python wrapper for the [Random Identity Generator API](https://apiverve.com/marketplace/randomidentitygenerator?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Installation

Using `pip`:

```bash
pip install apiverve-randomidentitygenerator
```

Using `pip3`:

```bash
pip3 install apiverve-randomidentitygenerator
```

---

## Configuration

Before using the Random Identity Generator API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient

# Initialize the client with your APIVerve API key
api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]")

query = {
    "count": 1,
    "includeAvatar": true
}

try:
    # Make the API call
    result = api.execute(query)

    # Print the result
    print(result)
except Exception as e:
    print(f"Error: {e}")
```

---

## Usage

The Random Identity Generator API documentation is found here: [https://docs.apiverve.com/ref/randomidentitygenerator](https://docs.apiverve.com/ref/randomidentitygenerator?utm_source=pypi&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```python
# Import the client module
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient

# Initialize the client with your APIVerve API key
api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]")
```

---

## Perform Request

Using the API client, you can perform requests to the API.

###### Define Query

```python
query = {
    "count": 1,
    "includeAvatar": true
}
```

###### Simple Request

```python
# Make a request to the API
result = api.execute(query)

# Print the result
print(result)
```

###### Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "count": 1,
    "identities": [
      {
        "name": "Dr. Brent Carter",
        "username": "Fannie_Treutel28",
        "email": "Greyson.DAmore99@hotmail.com",
        "phone": "862-207-2982 x6455",
        "website": "mervin.net",
        "company": {
          "name": "Runolfsson, Gaylord and Christiansen",
          "catchPhrase": "Profit-focused didactic algorithm",
          "bs": "brand ubiquitous paradigms"
        },
        "gender": "Male",
        "birthdate": "1978-11-23",
        "cell": "1-514-413-1724",
        "avatar": "https://storage.googleapis.com/apiverve/APIResources/faces/Male/40-50/87654321.jpg?X-Goog-Signature=..."
      }
    ]
  }
}
```

---

## Error Handling

The API client provides comprehensive error handling through the `RandomidentitygeneratorAPIClientError` exception. Here are some examples:

### Basic Error Handling

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient, RandomidentitygeneratorAPIClientError

api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]")

query = {
    "count": 1,
    "includeAvatar": true
}

try:
    result = api.execute(query)
    print("Success!")
    print(result)
except RandomidentitygeneratorAPIClientError as e:
    print(f"API Error: {e.message}")
    if e.status_code:
        print(f"Status Code: {e.status_code}")
    if e.response:
        print(f"Response: {e.response}")
```

### Handling Specific Error Types

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient, RandomidentitygeneratorAPIClientError

api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]")

query = {
    "count": 1,
    "includeAvatar": true
}

try:
    result = api.execute(query)

    # Check for successful response
    if result.get('status') == 'success':
        print("Request successful!")
        print(result.get('data'))
    else:
        print(f"API returned an error: {result.get('error')}")

except RandomidentitygeneratorAPIClientError as e:
    # Handle API client errors
    if e.status_code == 401:
        print("Unauthorized: Invalid API key")
    elif e.status_code == 429:
        print("Rate limit exceeded")
    elif e.status_code >= 500:
        print("Server error - please try again later")
    else:
        print(f"API error: {e.message}")
except Exception as e:
    # Handle unexpected errors
    print(f"Unexpected error: {str(e)}")
```

### Using Context Manager (Recommended)

The client supports the context manager protocol for automatic resource cleanup:

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient, RandomidentitygeneratorAPIClientError

query = {
    "count": 1,
    "includeAvatar": true
}

# Using context manager ensures proper cleanup
with RandomidentitygeneratorAPIClient("[YOUR_API_KEY]") as api:
    try:
        result = api.execute(query)
        print(result)
    except RandomidentitygeneratorAPIClientError as e:
        print(f"Error: {e.message}")
# Session is automatically closed here
```

---

## Advanced Features

### Debug Mode

Enable debug logging to see detailed request and response information:

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient

# Enable debug mode
api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]", debug=True)

query = {
    "count": 1,
    "includeAvatar": true
}

# Debug information will be printed to console
result = api.execute(query)
```

### Manual Session Management

If you need to manually manage the session lifecycle:

```python
from apiverve_randomidentitygenerator.apiClient import RandomidentitygeneratorAPIClient

api = RandomidentitygeneratorAPIClient("[YOUR_API_KEY]")

query = {
    "count": 1,
    "includeAvatar": true
}

try:
    result = api.execute(query)
    print(result)
finally:
    # Manually close the session when done
    api.close()
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=pypi&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=pypi&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
