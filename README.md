[![CircleCI](https://dl.circleci.com/status-badge/img/gh/AbhiRoy96/flink-iceberg-hive/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/AbhiRoy96/flink-iceberg-hive/tree/main)
![License](https://img.shields.io/github/license/AbhiRoy96/flink-iceberg-hive)
![Last Commit](https://img.shields.io/github/last-commit/AbhiRoy96/flink-iceberg-hive)
![Release](https://img.shields.io/github/v/release/AbhiRoy96/flink-iceberg-hive)
![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)
![Dependabot](https://img.shields.io/badge/dependabot-enabled-brightgreen)

# Apache Flink + Apache Iceberg + Hive Metastore

This repository provides a complete local development environment for working with **Apache Flink**, **Apache Iceberg**, and **Hive Metastore**. It uses **MinIO** as an S3-compatible object storage for the Iceberg warehouse.

## Architecture

- **Apache Flink**: Stream processing engine used to run SQL queries and data pipelines.
- **Apache Iceberg**: High-performance open table format for huge analytic datasets.
- **Hive Metastore**: Catalog service to manage Iceberg table metadata.
- **MinIO**: S3-compatible storage where the actual data (Parquet files) and metadata are stored.
- **PostgreSQL**: Backend database for the Hive Metastore.

## Prerequisites

- Docker and Docker Compose installed on your machine.

## Getting Started

### 1. Spin up the infrastructure

Start all services using Docker Compose:

```bash
docker-compose up -d
```

This will start Flink, MinIO, Hive Metastore, and PostgreSQL. It also automatically creates the `warehouse` bucket in MinIO.

### 2. Access the Flink SQL Client

Once the containers are running, you can enter the Flink SQL Client to start running queries:

```bash
docker exec -it flink ./bin/sql-client.sh
```

In the Flink SQL Client, set the execution mode to batch (this is required for analytical queries with sorting on non-time attributes):

```sql
SET 'execution.runtime-mode' = 'batch';
```

### 3. Setup the Iceberg Catalog

In the Flink SQL Client, run the following command to register the Iceberg catalog:

```sql
CREATE CATALOG iceberg_hive WITH (
    'type' = 'iceberg',
    'catalog-type'='hive',
    'uri' = 'thrift://hive-metastore:9083',
    'warehouse' = 's3a://warehouse',
    'hive-conf-dir' = './conf'
);
```

---

## Example Usage

### Create a Database and Table

```sql
-- Use the created catalog
USE CATALOG iceberg_hive;

-- Create a database
CREATE DATABASE `eshop_flink101`;

-- Use the database
USE `eshop_flink101`;

-- Create an inventory table
CREATE TABLE inventory (
    inventory_id STRING,
    product_id STRING,
    product_name STRING,
    sku STRING,
    quantity INT,
    warehouse_location STRING,
    unit_price DOUBLE,
    reorder_level INT,
    supplier_id STRING,
    category STRING,
    last_updated STRING,
    ts STRING
);
```

### Insert Data

```sql
INSERT INTO inventory
VALUES
    ('inv001', 'prod001', 'Product A', 'SKU-A-001', 150, 'Warehouse-CA', 100.00, 50, 'supp001', 'Electronics', '2024-04-03', '1234567890'),
    ('inv002', 'prod002', 'Product B', 'SKU-B-002', 200, 'Warehouse-NY', 150.00, 75, 'supp002', 'Furniture', '2024-04-03', '1234567890'),
    ('inv003', 'prod003', 'Product C', 'SKU-C-003', 75, 'Warehouse-TX', 200.00, 30, 'supp003', 'Clothing', '2024-04-03', '1234567890'),
    ('inv004', 'prod004', 'Product D', 'SKU-D-004', 300, 'Warehouse-CA', 50.00, 100, 'supp001', 'Electronics', '2024-04-03', '1234567890'),
    ('inv005', 'prod005', 'Product E', 'SKU-E-005', 25, 'Warehouse-FL', 500.00, 10, 'supp004', 'Appliances', '2024-04-03', '1234567890');
```

### Run Queries

**Check inventory:**
```sql
SELECT * FROM inventory;
```

**Find low stock items:**
```sql
SELECT 
    inventory_id,
    product_name,
    sku,
    quantity,
    reorder_level,
    warehouse_location
FROM inventory
WHERE quantity < reorder_level;
```

**Inventory value by warehouse:**
```sql
-- Ensure batch mode is set for sorting
SET 'execution.runtime-mode' = 'batch';

SELECT 
    warehouse_location,
    COUNT(*) as total_products,
    SUM(quantity) as total_quantity,
    SUM(quantity * unit_price) as total_value
FROM inventory
GROUP BY warehouse_location
ORDER BY total_value DESC;
```

## Monitoring

- **Flink Web UI**: [http://localhost:8081](http://localhost:8081)
![img.png](img.png)

- **MinIO Console**: [http://localhost:9001](http://localhost:9001) (User: `admin`, Password: `password`)
![img_1.png](img_1.png)
