# Development

* Backend: localhost:8000 (through Nginx)
* Frontend: localhost:3003 (straight through docker, to copy the live architecture)
* Nginx (on port 8000)
* Docker + Docker Compose

Make sure you have fabric installed:

```bash 
poetry install fabric3
```

To start development, once you have checked out the repository run the following:

```bash
cd project-noe
fab dev.setup_db
cd docker-compose up -d
fab dev.loaddata
```

# Production
* Backend: api.`<domain>`
* Frontend: `<domain>`
* Backend hosting: AWS EC2
* Frontend hosting: AWS S3 + Cloudfront + ACL
* DNS: Cloudflare
* Database: AWS RDS (PostGreSQL)