# Module Lab: Building Full CRUD RESTful APIs with Flask

## Learning Goals

- Implement RESTful API endpoints using Flask.
- Handle HTTP POST, PATCH, and DELETE methods to manage resource data.
- Accept and process JSON input using `request.get_json()`.
- Simulate persistent data using in-memory Python objects.
- Follow RESTful route conventions and return structured JSON responses.

---

# Introduction

In this lab, I built a **Full CRUD REST API** to manage a list of events.

The API allows users to:

- Create new events using `POST`
- Update existing events using `PATCH`
- Delete events using `DELETE`

The project simulates database-like behavior using **in-memory Python objects** and returns structured **JSON responses** with proper HTTP status codes.

This lab reinforces core backend development skills including:

- Route design
- Data mutation
- JSON handling
- Error handling
- RESTful conventions

---

# Setup Instructions

## Fork and Clone the Repository

1. Go to the provided GitHub repository link.
2. Fork the repository to your GitHub account.
3. Clone the forked repository to your local machine:

```bash
git clone <repo-url>
cd course-8-module-5-flask-full-crud-api-lab