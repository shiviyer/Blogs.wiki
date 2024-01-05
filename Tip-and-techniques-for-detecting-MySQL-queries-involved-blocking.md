Detecting MySQL queries involved in blocking, such as lock waits or deadlocks, is crucial for maintaining database performance and avoiding prolonged disruptions in service. Here are some tips and techniques to help you identify and address blocking queries in MySQL:

### 1. **Enable and Analyze the Slow Query Log**

- **Enable Slow Query Log**: This log records queries that take longer than a specified amount of time to execute, which can indicate blocking issues.
  
  ```sql
  SET GLOBAL slow_query_log = 'ON';
  SET GLOBAL long_query_time = X;  -- X is the threshold in seconds
  ```

- **Log Analysis**: Use tools like `pt-query-digest` to analyze the slow query log and identify queries that are potentially causing blocks.

### 2. **Use SHOW PROCESSLIST**

- **Active Process Inspection**: The `SHOW PROCESSLIST` command provides information about currently executing queries. Look for queries with a status of 'Locked' to identify blocking queries.
  
  ```sql
  SHOW FULL PROCESSLIST;
  ```

### 3. **Investigate Information Schema**

- **Lock Information**: The `INFORMATION_SCHEMA.INNODB_LOCKS` table shows information about locks held by transactions. `INFORMATION_SCHEMA.INNODB_LOCK_WAITS` shows which locks are waiting on other locks.
  
  ```sql
  SELECT * FROM INFORMATION_SCHEMA.INNODB_LOCK_WAITS;
  ```

### 4. **Use Performance Schema**

- **Detailed Lock Analysis**: MySQL's Performance Schema provides detailed data about locks. Check tables like `performance_schema.data_locks` and `performance_schema.data_lock_waits` for comprehensive lock information.

### 5. **Deadlock Detection**

- **InnoDB Deadlock Logs**: Enable `innodb_print_all_deadlocks` to log all deadlocks to the MySQL error log. Analyzing these logs can provide insights into the queries involved in deadlocks.

  ```ini
  [mysqld]
  innodb_print_all_deadlocks=ON
  ```

### 6. **Monitor Transaction Isolation Levels**

- **Adjust Isolation Levels**: Sometimes, the transaction isolation level can influence blocking behavior. Consider adjusting it (e.g., to `READ COMMITTED`) if you're experiencing excessive locking.

### 7. **Analyze Query Execution Plans**

- **Use EXPLAIN**: For identified slow or blocking queries, use `EXPLAIN` to understand their execution plans and look for opportunities for optimization.

### 8. **Optimize Index Usage**

- **Effective Indexing**: Ensure queries are utilizing indexes efficiently. Poorly indexed queries can lead to table scans, increasing the likelihood of locking.

### 9. **Application Code Review**

- **Review Application Logic**: Sometimes, the way the application interacts with the database (e.g., transaction management, query patterns) can lead to blocking. Review and optimize application code.

### 10. **Set Appropriate Lock Timeouts**

- **Configure Lock Wait Timeout**: Adjust `innodb_lock_wait_timeout` to control how long a transaction waits for a lock before giving up.

### Conclusion

Identifying blocking queries in MySQL requires a combination of log analysis, real-time process monitoring, and understanding of transactional behavior. Regularly monitoring these aspects and optimizing query performance can greatly reduce the occurrence of blocking, leading to more efficient database operations.


Source: https://minervadb.xyz/mysql-support/ 