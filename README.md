# Alzcare

Alzcare is a web application for Alzheimer's-related caregiver resources and patient tracking. The frontend is built with Next.js, React, and TypeScript; the Django backend provides JSON endpoints for patient records and predictions.

## Features

- Browse caregiver resources and information.
- Create and view patient records.
- Submit patient health details for a text-based prediction.
- Upload an MRI image for model inference.

Prediction outputs are experimental and are not medical diagnoses or a substitute for advice from a qualified healthcare professional.

## Tech stack

- **Frontend:** Next.js 15, React 18, TypeScript, Tailwind CSS, Clerk integration
- **Backend:** Django 5.1, SQLite, Django views returning JSON responses
- **Inference:** TensorFlow/Keras and joblib-based models

## Project layout

```text
frontend/   Next.js application
backend/    Django project, API, database, and static/media files
```

## Run locally

Run the backend and frontend in separate terminals.

### 1. Start the Django backend

Use Python 3.10, 3.11, or 3.12. From the repository root:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r reqirments.txt
python manage.py migrate
python manage.py runserver
```

The API is served at `http://localhost:8000/api/`.

### 2. Start the Next.js frontend

Use Node.js 20 or newer. In another terminal, from the repository root:

```bash
cd frontend
npm ci
```

Create `frontend/.env.local` with the backend URL:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

If using Clerk authentication, also configure `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` with keys from your Clerk application. Then start the frontend:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## API endpoints

All endpoints are relative to `/api/` and accept POST requests:

| Endpoint | Purpose |
| --- | --- |
| `/patients` | List patients for a user |
| `/add_patient` | Create a patient record |
| `/upload` | Upload an MRI image and request a prediction |
| `/text_class` | Request a prediction from patient health details |
| `/patient_data` | Read or save patient assessment data |

## Model files

The inference code expects `mri_modelll.h5` and `model.joblib.dat` in the backend working directory. These files are not included in this repository; provide the corresponding trained model artifacts before using the prediction endpoints.

## Development notes

- The backend uses SQLite by default and stores uploaded files in `backend/media/`.
- Django settings currently enable development configuration. Review `DEBUG`, `SECRET_KEY`, `ALLOWED_HOSTS`, CORS, and database settings before deploying.
- Patient information and uploaded scans can be sensitive. Use appropriately protected storage and access controls; do not use real patient data in an unsecured development setup.
