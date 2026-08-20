Database Sharding Learning Project

A hands-on project for learning and understanding database sharding using SQL Server. The project distributes tenant-based order data across three separate databases (shards).
Architecture

The project uses three databases:
Database	Tenant Range
MyApp_Shard1	1–100
MyApp_Shard2	101–200
MyApp_Shard3	201–300

Data is distributed based on TenantId, allowing each shard to manage a specific range of tenants.
Table Structure

The same Orders table exists in all three databases.

CREATE TABLE Orders
(
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    TenantId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL
);

Order Model

public class Order
{
    public long Id { get; set; }
    public int TenantId { get; set; }
    public decimal Amount { get; set; }
}

Shard 1 – MyApp_Shard1

USE MyApp_Shard1;
GO

CREATE TABLE Orders
(
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    TenantId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL
);
GO

INSERT INTO Orders (TenantId, Amount)
VALUES
(1, 100),
(1, 200),
(50, 500),
(50, 750);
GO

Shard 2 – MyApp_Shard2

USE MyApp_Shard2;
GO

CREATE TABLE Orders
(
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    TenantId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL
);
GO

INSERT INTO Orders (TenantId, Amount)
VALUES
(101, 300),
(101, 400),
(150, 600),
(150, 900);
GO

Shard 3 – MyApp_Shard3

USE MyApp_Shard3;
GO

CREATE TABLE Orders
(
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    TenantId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL
);
GO

INSERT INTO Orders (TenantId, Amount)
VALUES
(201, 500),
(201, 700),
(250, 800),
(250, 1200);
GO

Sample Data Distribution
Shard	Tenant IDs	Sample Orders
MyApp_Shard1	1, 50	4
MyApp_Shard2	101, 150	4
MyApp_Shard3	201, 250	4
Learning Objectives

This project demonstrates:

   * Database sharding
   * Horizontal data partitioning
   * Tenant-based sharding
   * Multiple SQL Server databases
   * Shard selection based on TenantId
   * Distributed data management
   * Working with the same schema across multiple databases

Pros

   * Better performance with large data
   * Easy to scale by adding more shards
   * Reduces load on a single database
   * Data is distributed between multiple databases
   * Useful for multi-tenant applications

Cons

   * More complex application logic
   * Cross-shard queries are difficult
   * Data migration between shards can be difficult
   * More databases to maintain
   * Transactions across multiple shards are more complicated


   # Note: This is a learning project created to understand the fundamentals of database sharding and can be extended with shard routing, 
   centralized shard configuration, cross-shard queries, and globally unique identifiers.
