# Django Notes App — Three-Tier Docker Deployment

A Django-based notes application packaged with Docker Compose. The repository includes an Nginx reverse proxy, a Django application served by Gunicorn, and a MySQL database.

## Architecture

~~~text
                 Browser
                    |
                 Port 80
                    |
                 Nginx
                    |
             Django + Gunicorn
                 Port 8000
                    |
                  MySQL
              Persistent volume
~~~

## Technology

- **Application:** Python 3.9, Django
- **Application server:** Gunicorn
- **Reverse proxy:** Nginx
- **Database:** MySQL
- **Containers:** Docker and Docker Compose
- **CI/CD example:** Jenkinsfile (currently references an external upstream repository and shared Jenkins library; it is not a ready-to-run pipeline for this repository)

## Repository layout

~~~text
.
├── api/
├── mynotes/
├── notesapp/
├── nginx/
│   ├── Dockerfile
│   └── default.conf
├── Dockerfile
├── docker-compose.yml
├── manage.py
├── requirements.txt
└── README.md
~~~

## Prerequisites

- Docker Engine or Docker Desktop
- Docker Compose plugin
- Git

## Run with Docker Compose

1. Clone the repository:

   ~~~bash
   git clone https://github.com/yashraj-1012/3-Tier-Application-with-Docker-Compose.git
   cd 3-Tier-Application-with-Docker-Compose
   ~~~

2. Review the Django environment configuration expected by the application. The Compose service loads its environment from a root-level .env file. Keep credentials local and do not publish real secrets.

3. Build and start the services:

   ~~~bash
   docker compose up --build
   ~~~

4. Open the application through Nginx at http://localhost.

The Compose configuration also maps the Django service to port 8000 for local access.

## Useful commands

View service status:

~~~bash
docker compose ps
~~~

Follow logs:

~~~bash
docker compose logs -f
~~~

Stop containers:

~~~bash
docker compose down
~~~

Stop containers and remove the Compose-managed volumes:

~~~bash
docker compose down -v
~~~

Only use the last command when you intend to delete persisted local database data.

## Important notes

- The current Compose file contains demonstration database credentials. Replace them with secure local values before using this setup beyond a disposable development environment.
- The Django container runs migrations during startup.
- The repository currently includes a Jenkinsfile that clones a different repository and depends on a custom shared library. Review and adapt it before treating it as this project's CI/CD pipeline.
- This repository is a learning/demo deployment, not a hardened production configuration.

## Future improvements

- Move all database credentials into environment variables and remove tracked secrets.
- Add health-based dependency conditions and a dedicated database health check.
- Add automated tests and a CI pipeline targeting this repository.
- Pin and regularly update container image versions.
- Add production-ready secret management and HTTPS termination.

---

**Author:** Yashraj Maddi  
[GitHub](https://github.com/yashraj-1012) · [LinkedIn](https://www.linkedin.com/in/yashraj-maddi00/)
