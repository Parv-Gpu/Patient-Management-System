# Patient Management System API

A fully functional RESTful API built with **FastAPI** to manage patient records efficiently.  
It supports full **CRUD operations** and automatically computes **BMI** and **health verdict** for each patient.

---

## Screenshots

### Swagger UI - Interactive API Docs
<img width="1469" height="822" alt="ui png" src="https://github.com/user-attachments/assets/892f7fbb-ea48-4a04-9c93-057a3d5d0c8c" />
<img width="1395" height="801" alt="Create_patient" src="https://github.com/user-attachments/assets/c26be84e-ea97-43fd-964e-09e24550ef17" />
<img width="1406" height="793" alt="view_new_patient" src="https://github.com/user-attachments/assets/b0387973-fcb9-4158-96e5-41a176a729ec" />




> Test all endpoints directly from your browser at `http://127.0.0.1:8000/docs`

---

## Features

-  View all patients or fetch a specific patient by ID
-  Add new patient records
-  Update existing patient details
-  Delete patient records
-  Auto-calculates **BMI** from height and weight
-  Auto-assigns **health verdict** — Underweight / Normal / Obese
-  Sort patients by **height**, **weight**, or **BMI** in ascending or descending order
-  Auto-generated **Swagger UI** and **ReDoc** documentation

---

## Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Core language |
| FastAPI | Web framework |
| Pydantic | Data validation & schema |
| Uvicorn | ASGI server |
| JSON | Lightweight file-based storage |

---

## Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/your-username/patient-management-api.git
cd patient-management-api
```

**2. Install dependencies**
```bash
pip install fastapi uvicorn
```

**3. Run the server**
```bash
uvicorn main:app --reload
```

**4. Open in browser**

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Welcome message |
| `GET` | `/about` | About the API |
| `GET` | `/view` | Get all patients |
| `GET` | `/patient/{patient_id}` | Get a specific patient by ID |
| `GET` | `/sort?sort_by=bmi&order=asc` | Sort patients by field |
| `POST` | `/create` | Create a new patient |
| `PUT` | `/edit/{patient_id}` | Update an existing patient |
| `DELETE` | `/delete/{patient_id}` | Delete a patient |

---

## Patient Schema

### Input Fields

| Field | Type | Validation | Description |
|-------|------|------------|-------------|
| `id` | string | required | Unique patient ID e.g. `P001` |
| `name` | string | required | Full name of the patient |
| `city` | string | required | City of residence |
| `age` | int | 1 to 119 | Age of the patient |
| `gender` | string | male / female / others | Gender |
| `height` | float | > 0 | Height in **meters** |
| `weight` | float | > 0 | Weight in **kilograms** |

### Auto-Computed Fields

| Field | Type | Description |
|-------|------|-------------|
| `bmi` | float | Calculated as `weight / height²` |
| `verdict` | string | Underweight / Normal / Obese |

---

## Sample Request

### Create a Patient — `POST /create`

```json
{
  "id": "P001",
  "name": "Rohit Sharma",
  "city": "Mumbai",
  "age": 30,
  "gender": "male",
  "height": 1.75,
  "weight": 70
}
```

### Sample Response

```json
{
  "message": "patient created successfully"
}
```

---

## Project Structure

---

## API Documentation

Once the server is running, FastAPI auto-generates interactive docs:

| Tool | URL |
|------|-----|
| Swagger UI | `http://127.0.0.1:8000/docs` |
| ReDoc | `http://127.0.0.1:8000/redoc` |
| OpenAPI JSON | `http://127.0.0.1:8000/openapi.json` |

---



---

## Author

Parv Gupta 

[GitHub](https://github.com/Parv-Gpu)
