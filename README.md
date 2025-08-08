# Inventory Service

## Description

The `Inventory Service` is a microservice responsible for managing product stock. Its primary function is to verify the availability of a product in the inventory. It uses a NoSQL database (MongoDB) for greater flexibility in the data schema.

## Technologies

-   **Language**: Java 17
-   **Framework**: Spring Boot
-   **Database**: MongoDB
-   **Containerization**: Docker

## API Endpoints

| Method | URL | Description |
| :--- | :--- | :--- |
| `GET` | `/api/inventory/{sku-code}` | Checks if a specific product is in stock, returning `true` or `false`. |

## How to Run

To run this service, make sure you have Docker installed. Navigate to the project's root directory and run the following command to build the Docker image and start the service along with the MongoDB database:

```bash
docker-compose up --build