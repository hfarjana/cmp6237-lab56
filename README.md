# Jenkins CI/CD Pipeline

A Flask web application built and tested automatically using Jenkins, GitHub and Docker. Completed for CMP6237 Labs 5 and 6.

## What the pipeline does

1. **Checkout SCM:** Jenkins retrieves the latest code from GitHub.
2. **Build and run:** Builds the Docker image and starts the Flask application.
3. **Test:** Runs an automated HTTP test using curl.

## Technologies used

- Jenkins
- Git and GitHub
- Docker
- Linux and Bash
- Python and Flask

## Project files

- `Jenkinsfile` - Defines the Jenkins pipeline.
- `sample_app.py` - Flask application.
- `web-app.sh` - Builds and runs the Docker container.
- `test-app.sh` - Tests the application response.
- `requirements.txt` - Python dependencies.
- `templates/` - HTML templates.
- `static/` - CSS and static files.

## Results

 Jenkins Build | Result

 #1  Failed: incorrect Git branch configuration
 #2  Passed 
 #3  Passed 
 #4  Passed 

Builds #3 and #4 successfully completed the build and automated test stages.

## Skills demonstrated

- CI/CD pipeline configuration
- Git version control
- Docker image and container management
- Linux command-line operations
- Bash scripting
- Automated HTTP testing
- Troubleshooting

## GitHub Repository

[View the project](https://github.com/hfarjana/cmp6237-lab56)
