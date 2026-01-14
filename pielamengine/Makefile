# Project Variables
PROJECT_NAME = pielamengine
PYTHON = python
PIP = pip
MANAGE = python manage.py

# Development Commands
.PHONY: install
install:
	$(PIP) install --upgrade pip
	$(PIP) install -r requirements/dev.txt

.PHONY: install-prod
install-prod:
	$(PIP) install --upgrade pip
	$(PIP) install -r requirements/prod.txt

.PHONY: clean
clean:
	find . -type f -name "*.pyc" -delete
	find . -type d -name "__pycache__" -delete
	rm -rf *.egg-info/
	rm -rf build/
	rm -rf dist/
	rm -rf .pytest_cache/
	rm -rf .mypy_cache/

.PHONY: migrate
migrate:
	$(MANAGE) migrate

.PHONY: makemigrations
makemigrations:
	$(MANAGE) makemigrations

.PHONY: createsuperuser
createsuperuser:
	$(MANAGE) createsuperuser

.PHONY: runserver
runserver:
	$(MANAGE) runserver

.PHONY: runserver-prod
runserver-prod:
	gunicorn $(PROJECT_NAME).wsgi:application --bind 0.0.0.0:8000

.PHONY: test
test:
	pytest

.PHONY: test-cov
test-cov:
	pytest --cov=pielam --cov-report=html --cov-report=term

.PHONY: lint
lint:
	flake8 pielam/
	black --check .
	isort --check-only .

.PHONY: format
format:
	black .
	isort .

.PHONY: check
check:
	mypy pielam/
	flake8 pielam/

.PHONY: collectstatic
collectstatic:
	$(MANAGE) collectstatic --noinput

.PHONY: shell
shell:
	$(MANAGE) shell

.PHONY: celery-worker
celery-worker:
	celery -A $(PROJECT_NAME) worker --loglevel=info

.PHONY: celery-beat
celery-beat:
	celery -A $(PROJECT_NAME) beat --loglevel=info

.PHONY: docker-build
docker-build:
	docker-compose build

.PHONY: docker-up
docker-up:
	docker-compose up -d

.PHONY: docker-down
docker-down:
	docker-compose down

.PHONY: docker-prod-up
docker-prod-up:
	docker-compose -f docker-compose.prod.yml up -d

.PHONY: docker-prod-down
docker-prod-down:
	docker-compose -f docker-compose.prod.yml down

.PHONY: docker-shell
docker-shell:
	docker-compose exec web bash

.PHONY: docker-db-shell
docker-db-shell:
	docker-compose exec db psql -U postgres -d pielam_db

.PHONY: reset-db
reset-db:
	$(MANAGE) flush --noinput

.PHONY: seed-data
seed-data:
	python scripts/seed_data.py

.PHONY: backup-db
backup-db:
	docker-compose exec db pg_dump -U postgres -d pielam_db > backups/db_backup_$(shell date +%Y%m%d_%H%M%S).sql

.PHONY: help
help:
	@echo "Available commands:"
	@echo "  install           - Install development dependencies"
	@echo "  migrate           - Run database migrations"
	@echo "  makemigrations    - Create database migrations"
	@echo "  runserver         - Start development server"
	@echo "  test              - Run tests"
	@echo "  test-cov          - Run tests with coverage"
	@echo "  lint              - Lint code"
	@echo "  format            - Format code"
	@echo "  check             - Run type checking and linting"
	@echo "  docker-up         - Start Docker containers"
	@echo "  docker-down       - Stop Docker containers"
	@echo "  shell             - Open Django shell"
	@echo "  celery-worker     - Start Celery worker"
	@echo "  celery-beat       - Start Celery beat scheduler"