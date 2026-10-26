# SQL
> **Status: Planned.** Silo has no SQL engine over its own data yet; these are design examples of the SQL it is meant to accept.

### Framing
#### Multiple queries per batch
``` sql
--- Multiple Queries
SELECT COUNT(*) fileCount FROM [silo].[Files]
SELECT COUNT(*) diagCount FROM [silo].[Diagrams]

--- Line line syntax
SELECT COUNT(*) fileCount FROM [silo].[Files]; SELECT COUNT(*) diagCount FROM [silo].[Diagrams]

--- Results in:
--  #set({Files: #table((fileCount), (10)),
--        Diagrams: #table((diagCount), (2))})
```
### Multiple batches per command

``` sql
USE [database]
INSERT [local].[table2] VALUES (19, 65, 9, 17)
GO
EXEC silo_store_object 'System.Version', 'lastVer', '1.0.0.0' 
GO
INSERT [local].[table] VALUES (1, 9, 9, 2, 1, 1, 2, 4)
GO
```

### Selection
``` sql
-- Selection
SELECT * FROM [silo].[Diagrams]
```
### Projection
``` sql
-- Projection
SELECT * INTO [local].[ProjectPeople]
    FROM [runtime].[System.Diagnostics.Process].[GetProcesses]()
```

### Insertion
``` sql
-- Insertion
INSERT INTO [local].[DeviceTypes]
    [Name], [Serial] 
    VALUES ('TESTDEVICE2', 'MXU28C9F1C')
```
### Transclusion
``` sql
-- Transclusion
INSERT INTO [local].[DeviceTypes]
  [Name], [Serial] 
  SELECT [Name], [Value] 
    FROM [silo].[Stored].[String]
    WHERE [Serial] IS NOT NULL
```

### Transformation
```
-- Transformation
UPDATE [local].[DeviceTypes]
    SET Serial = TRIM(Serial)
    WHERE Serial LIKE 
        CONCAT('%[ ', CHAR(9), ']%')
```

### Aggregation
``` sql
-- Aggregation
SELECT d.*, p.DisplayName
   FROM [local].[DeviceTypes] d
   JOIN [local].[ProjectPeople] p
-- or LEFT JOIN ...
-- or INNER JOIN ...
-- or CROSS JOIN ...
     ON d.Owner = p.Email
  WHERE p.Status = 2 -- Active
    AND d.Status = 4 -- Assigned

```
### Subqueries

``` sql
-- Subqueries
    SELECT * FROM
        (SELECT Email from ProjectPeople) e
    CROSS APPLY
        (SELECT COUNT(*) NumTotal,
                COUNT(CASE WHEN h.Status = 4 THEN 1 END) NumAssigned,
                MAX(h.LastSeen) MostRecentSeen
                FROM Devices h
                WHERE Owner = e.Email) hw
    WHERE hw.NumTotal > 0

```
### Truncation
``` sql
-- Truncation
TRUNCATE TABLE [local].[sales]
```
### Creation
``` sql
-- Truncation
CREATE TABLE [local].[dairy] (
    id int PRIMARY KEY IDENTITY(1,1), 
    milkfat double NOT NULL,
    productId int REFERENCES [local].[dairyProduct].[productId],
    displayName nvarchar(120) NOT NULL)
```
### Deletion
``` sql
-- Truncation
DROP TABLE [local].[dairy]
DROP VIEW [local].[milk_view]
DROP FUNCTION  [local].[function]
DROP PROCEDURE [local].[procedure]
```
### Alteration
``` sql
-- Truncation
ALTER TABLE [local].[dairy] ADD (newColumn int DEFAULT(0))
ALTER TABLE [local].[dairy] DROP colName

```
