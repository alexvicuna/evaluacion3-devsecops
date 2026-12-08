# Evaluación 3 - OCY1102 - Pipeline DevSecOps
App Flask vulnerable a XSS + Jenkins + Docker + OWASP ZAP + Grafana + Dependabot.

- `app.py`: app (versión vulnerable inicial)
- `Jenkinsfile`: Build, Test (Bandit), Deploy, ZAP Scan
- `jenkins/Dockerfile`: imagen de Jenkins con docker CLI y Bandit
- `monitoring/`: Prometheus + cAdvisor + Grafana (`docker compose up -d`)
- `.github/dependabot.yml`: gestión de dependencias
