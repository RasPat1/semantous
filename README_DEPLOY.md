# Deployment Instructions

## Vercel Deployment

This application is configured for easy deployment on Vercel.

### Prerequisites

- A Vercel account
- Vercel CLI installed (`npm i -g vercel`) or connection to your Git repository

### Steps

1.  **Clone the repository** (if you haven't already).

2.  **Deploy using Vercel CLI:**

    ```bash
    vercel
    ```

    Follow the prompts to link the project to your Vercel account.

3.  **Environment Variables:**

    For production security, you should set the `SECRET_KEY` environment variable.

    - Go to your Vercel Project Dashboard.
    - Navigate to **Settings** > **Environment Variables**.
    - Add a new variable:
        - Key: `SECRET_KEY`
        - Value: [Generate a random string, e.g., using `openssl rand -hex 32`]

    If you do not set this, the application will use a default development key, which is not secure for production and might be guessed. However, it will prevent session invalidation on cold starts.

4.  **Visit your site:**

    Vercel will provide a URL (e.g., `https://your-project.vercel.app`).

### Dependencies

The project is configured with a lightweight `requirements.txt` optimized for Vercel deployment, which includes:
- Flask
- requests

The application uses the ConceptNet API for semantic similarity, so it does not require heavy machine learning models to be loaded on the server.

**Note for Local Development:**
The original `requirements.txt` containing heavy dependencies (sentence-transformers, gensim, etc.) has been renamed to `requirements_local.txt`. If you wish to run the heavy version of the game locally (`app.py`), please install dependencies from that file:

```bash
pip install -r requirements_local.txt
```
