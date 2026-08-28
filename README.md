# Patient Management System API

A RESTful **Patient Management System API** built using **FastAPI** and **Pydantic**.
This project provides APIs to create, view, update, delete, and sort patient records, with automatic **BMI calculation** and **health verdict generation**.

---

## Tech Stack

* **Python**
* **FastAPI**
* **Pydantic**
* **Uvicorn**
* **JSON** — used as a lightweight database

---

## Features

* Create new patient records
* View all patients
* View a specific patient using `patient_id`
* Update patient information
* Delete patient records
* Sort patients by:

  * Height
  * Weight
  * BMI
* Automatic BMI calculation
* Automatic health verdict based on BMI
* Request validation using Pydantic
* Path and Query parameter validation
* Proper HTTP error handling
* Interactive API documentation using Swagger UI

---

## Project Structure

```text
patient-management-system/
│
├── main.py
├── patients.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone [<your-github-repository-url>](https://github.com/Suraj8267/FastAPI_DMP_API.git)
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install fastapi uvicorn
```

---

## Run the Application

Start the FastAPI server using Uvicorn:

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

### Swagger API Documentation

FastAPI automatically provides interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

You can use Swagger UI to test all API endpoints directly from your browser.

---

# API Endpoints

## 1. Home

**GET /**

Returns a welcome message.

### Response

```json
{
  "message": "Patient Management System API"
}
```

---

## 2. About

**GET /about**

Returns information about the API.

### Response

```json
{
  "message": "A fully functional API to manage your patient records"
}
```

---

## 3. View All Patients

**GET /view**

Returns all patient records stored in `patients.json`.

### Example

```text
GET /view
```

---

## 4. View a Patient

**GET /patient/{patient_id}**

Fetches a specific patient using their ID.

### Example

```text
GET /patient/P001
```

### Response

```json
{
  "name": "Rahul",
  "city": "Delhi",
  "age": 25,
  "gender": "male",
  "height": 1.75,
  "weight": 70,
  "bmi": 22.86,
  "verdict": "Normal"
}
```

If the patient does not exist:

```json
{
  "detail": "Patient Not Found"
}
```

---

## 5. Sort Patients

**GET /sort**

Sort patient records based on height, weight, or BMI.

### Query Parameters

| Parameter | Required | Values                    |
| --------- | -------- | ------------------------- |
| `sort_by` | Yes      | `height`, `weight`, `bmi` |
| `order`   | No       | `asc`, `desc`             |

### Example

Sort by BMI in ascending order:

```text
GET /sort?sort_by=bmi&order=asc
```

Sort by weight in descending order:

```text
GET /sort?sort_by=weight&order=desc
```

---

## 6. Create Patient

**POST /create**

Creates a new patient.

### Request Body

```json
{
  "id": "P001",
  "name": "Rahul",
  "city": "Delhi",
  "age": 25,
  "gender": "male",
  "height": 1.75,
  "weight": 70
}
```

The API validates the request body using **Pydantic**.

BMI and health verdict are calculated automatically.

### Response

```json
{
  "message": "patient created successfully"
}
```

---

## 7. Update Patient

**PUT /edit/{patient_id}**

Updates an existing patient's information.

### Example

```text
PUT /edit/P001
```

### Request Body

You can update one or multiple fields:

```json
{
  "weight": 75,
  "height": 1.76
}
```

After updating, the patient's BMI and verdict are automatically recalculated.

### Response

```json
{
  "message": "patient updated"
}
```

---

## 8. Delete Patient

**DELETE /delete/{patient_id}**

Deletes a patient record.

### Example

```text
DELETE /delete/P001
```

### Response

```json
{
  "message": "Patient deleted"
}
```

---

# 🧮 BMI Calculation

BMI is calculated automatically using:

```text
BMI = Weight / Height²
```

For example:

```text
Weight = 70 kg
Height = 1.75 m

BMI = 70 / (1.75²)
    = 22.86
```

---

# Health Verdict

The API generates a verdict based on BMI:

|          BMI | Verdict     |
| -----------: | ----------- |
|     `< 18.5` | Underweight |
| `18.5 – <25` | Normal      |
|   `25 – <30` | Normal      |
|      `>= 30` | Obese       |

---

# Data Validation

Pydantic is used to validate incoming patient data.

Examples of validation rules:

* Age must be greater than `0` and less than `120`
* Height must be greater than `0`
* Weight must be greater than `0`
* Gender must be one of:

  * `male`
  * `female`
  * `others`
* Required fields cannot be missing

Invalid requests automatically return validation errors from FastAPI/Pydantic.

---

# Concepts Covered

This project demonstrates several important FastAPI concepts:

* FastAPI application creation
* GET, POST, PUT and DELETE requests
* Path parameters
* Query parameters
* Request body
* Pydantic `BaseModel`
* `Field()` validation
* `Annotated`
* `Literal`
* `Optional`
* Computed fields
* `HTTPException`
* `JSONResponse`
* JSON file handling
* Data validation
* CRUD operations
* Sorting with Python `sorted()`
* Lambda functions
* Uvicorn
* Swagger/OpenAPI documentation

---

## Future Improvements

Possible improvements for the project:

* Replace JSON storage with PostgreSQL/MySQL
* Add SQLAlchemy ORM
* Add authentication and authorization
* Add pagination
* Add search and filtering
* Add unit tests using Pytest
* Dockerize the application
* Add CI/CD pipeline
* Deploy the API to a cloud platform

---

## Author

**Suraj Singh**

Built as a learning project to understand **FastAPI, Pydantic, REST APIs, backend development, and API validation**.

