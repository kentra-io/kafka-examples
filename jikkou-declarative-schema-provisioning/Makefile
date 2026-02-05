.PHONY: help all start-containers jikkou-apply down

help:
	@echo "Available commands:"
	@echo "  make all                  - Start containers and apply Jikkou resources"
	@echo "  make start-containers     - Start Docker containers"
	@echo "  make jikkou-apply         - Apply Jikkou resources"
	@echo "  make down                 - Stop and remove containers"

all: start-containers jikkou-apply

start-containers:
	docker compose up -d

jikkou-apply:
	docker compose --profile jikkou run --rm jikkou

down:
	docker compose down --volumes
