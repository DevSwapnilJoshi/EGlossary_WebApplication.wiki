Here’s a **Wiki‑ready format** you can copy directly into your documentation. I’ve broken it into clear sections for **duplicate deletion**, **max sales query**, and the **transactional integrity scenario**.  

---

## 📘 SQL Interview Questions & Answers

---

### **1️⃣ Delete Duplicate Records from Employee Table**

**Requirement:**  
Delete duplicate records based on `EmployeeName` and `EmployeeCode`, keeping only one unique entry.

**Approach 1: Using CTE with ROW_NUMBER()**
```sql
WITH CTE AS (
    SELECT EmployeeName, EmployeeCode,
           ROW_NUMBER() OVER (PARTITION BY EmployeeName, EmployeeCode ORDER BY EmployeeName) AS rn
    FROM Employee
)
DELETE FROM CTE WHERE rn > 1;
```

**Approach 2: Using Subquery**
```sql
DELETE FROM Employee
WHERE EmployeeId NOT IN (
    SELECT MIN(EmployeeId)
    FROM Employee
    GROUP BY EmployeeName, EmployeeCode
);
```

**Approach 3: Using Table Variable**
```sql
DECLARE @Temp TABLE (EmployeeId INT);

INSERT INTO @Temp
SELECT MIN(EmployeeId)
FROM Employee
GROUP BY EmployeeName, EmployeeCode;

DELETE FROM Employee
WHERE EmployeeId NOT IN (SELECT EmployeeId FROM @Temp);
```

**Key takeaway:**  
> Use `ROW_NUMBER()` or `GROUP BY` to identify duplicates and delete while preserving one unique record.

---

### **2️⃣ Find Maximum Sales by User**

**Input Table:**
```
User   Sales
John   5
Sen    10
John   3
Sen    6
```

**Expected Output:**
```
User   Sales
John   5
Sen    10
```

**Query:**
```sql
SELECT [User], MAX(Sales) AS Sales
FROM Employee
GROUP BY [User];
```

**Alternative with Window Function:**
```sql
SELECT [User], Sales
FROM (
    SELECT [User], Sales,
           ROW_NUMBER() OVER (PARTITION BY [User] ORDER BY Sales DESC) AS rn
    FROM Employee
) AS Ranked
WHERE rn = 1;
```

**Key takeaway:**  
> Use `MAX()` with `GROUP BY` or `ROW_NUMBER()` to get the highest sales per user.

---

### **3️⃣ Transactional Integrity with Selective Rollback**

**Scenario:**  
- Tables: `Sales`, `Stock`, `SalesProduct`, `SalesAudit`  
- Requirement: Rollback `Sales`, `Stock`, `SalesProduct` on error, but always commit `SalesAudit`.

**Solution:**
```sql
BEGIN TRANSACTION;

SAVE TRANSACTION BeforeBusiness;

-- Insert audit entry first
INSERT INTO SalesAudit (AuditMessage, AuditStatus, Timestamp)
VALUES ('Transaction started for ProductId = 101', 'Initiated', GETDATE());

BEGIN TRY
    -- Business logic
    INSERT INTO Sales (...) VALUES (...);
    UPDATE Stock SET Quantity = Quantity - @Qty WHERE ProductId = @ProductId;
    INSERT INTO SalesProduct (...) VALUES (...);

    -- Update audit to success
    UPDATE SalesAudit
    SET AuditStatus = 'Success', AuditMessage = 'Transaction succeeded'
    WHERE AuditId = SCOPE_IDENTITY();

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    -- Update audit to failure
    UPDATE SalesAudit
    SET AuditStatus = 'Failure', AuditMessage = ERROR_MESSAGE()
    WHERE AuditId = SCOPE_IDENTITY();

    -- Rollback only business logic
    ROLLBACK TRANSACTION BeforeBusiness;

    COMMIT TRANSACTION; -- commit audit entry
END CATCH;
```

**Key takeaway:**  
> Use **SAVEPOINT** and **partial rollback** to preserve audit logs while rolling back business logic.

---

### 📘 Wiki Copy Format

```
## SQL Interview Questions & Answers

### Question
[Insert question here]

### Answer
[Insert SQL code or explanation here]

### Key takeaway
[Insert summary insight here]
```

---

👉 This format is clean, structured, and easy to paste into Confluence, GitHub Wiki, or internal documentation.  

Would you like me to also prepare a **side‑by‑side comparison table** (CTE vs Subquery vs Table Variable) so you can present trade‑offs clearly during interviews?