# FoodStream - Food Ordering Analytics System

FoodStream is a robust, highly-available food delivery analytics platform. It leverages a modern big data stack including Apache Kafka, Apache Cassandra, Apache Spark, and Flask to provide real-time intelligence and streaming analytics.

## 🚀 Architecture & Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Dashboard UI)
- **API Service**: Flask-based API handling incoming data streams and queries
- **Message Broker**: Apache Kafka for high-throughput, fault-tolerant event streaming
- **Data Processing (ETL)**: Streaming service for real-time ETL processing
- **Analytics & ML**: PySpark (Spark SQL) for large-scale data aggregation and Machine Learning models for predictive analytics
- **Database**: Apache Cassandra for scalable, distributed NoSQL data storage
- **Containerization**: Docker & Docker Compose for seamless deployment (including AWS EC2 configurations)

## 📁 Project Structure

- `/frontend` - Web interface for the live analytics dashboard
- `/services/api_service` - REST API for data ingestion and dashboard communication
- `/services/producer_service` - Kafka producer streaming food delivery events
- `/services/streaming_service` - ETL processes transforming streaming data
- `/services/analytics_service` - Spark SQL analytics and ML predictive models
- `/docker` - Docker Compose configurations for local and cloud deployments

## 🛠️ Getting Started

### Prerequisites
- [Docker](https://www.docker.com/) and Docker Compose
- Python 3.8+ (if running services locally outside of Docker)
- Java/Hadoop utils (configured in `/hadoop` for Windows environments)

### Running the Application

1. Spin up the infrastructure (Kafka, Cassandra, etc.) using Docker Compose:
   ```bash
   cd docker
   docker-compose up -d
   ```

2. Run the application services using the provided shell script:
   ```bash
   ./run.sh
   ```

3. Access the FoodStream live dashboard via your web browser.
