# Flask + Docker + Jenkins CI/CD

This is a mini-project showing how to set up a simple Flask application,
containerize it with Docker, and automate deployment using Jenkins CI/CD.

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/flask-docker-jenkins.git
cd flask-docker-jenkins

# Build the Docker image
docker build -t flask-docker-jenkins .

# Run the container
docker run -p 5000:5000 flask-docker-jenkins

