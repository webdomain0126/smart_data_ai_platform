# Smart Data AI Platform

A containerized **FastAPI** application for analyzing and searching datasets. Built with Python 3.12 and Docker, featuring endpoints for data analysis and keyword search. Easy to run locally with Docker and includes Swagger API docs.

---

## Features

- ✅ Analyze dataset (`/analyze`) → total items, first & last item  
- ✅ Search dataset by keyword (`/search?keyword=...`)  
- ✅ Containerized using Docker  
- ✅ FastAPI provides Swagger docs (`/docs`)  

---

## Project Structure

```text
smart_data_ai_platform/
├─ app/                  # Python modules
├─ docker/               # Dockerfile
├─ requirements.txt      # Python dependencies
├─ README.md
├─ .gitignore
How to Run Locally
1. Clone the repo
git clone https://github.com/webdomain0126/smart_data_ai_platform.git
cd smart_data_ai_platform

2. Build Docker image
docker build -t smart_data_ai_image -f docker/Dockerfile .

3. Run the container
docker run -p 8000:8000 smart_data_ai_image

4. Open in browser

Home: http://localhost:8000/

Analyze: http://localhost:8000/analyze

Search: http://localhost:8000/search?keyword=apple

Swagger docs: http://localhost:8000/docs

Visual Diagram
          +------------------+
          |   FastAPI App     |
          +------------------+
          |   main.py        |
          |   ai_analysis.py |
          |   search.py      |
          |   data_utils.py  |
          +------------------+
                     |
                     v
           +----------------+
           |  Sample Data   |
           +----------------+
                     |
                     v
           +----------------+
           | Docker Image   |
           | python:3.12    |
           +----------------+
                     |
                     v
           +----------------+
           |  Browser/API   |
           +----------------+

Technologies Used

Python 3.12

FastAPI

Docker

Uvicorn

Author

Taslima Akhter
🔗 GitHub: webdomain0126

🔗 LinkedIn: freelancertisa



