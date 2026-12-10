- Spring framework provides a consistent abstraction for transaction management that delivers following benefits
  - consistent programming model across different transaction apis, such as JDBC, Hibernate, JPA....,etc

 # Propagation
 - Propagation.Required  (default Propagation, if any existing txn join that if not create new)
 - Propagation.Requires_New (Suspend existing txn and create new one)
   - Use case ---> audit log (in case of any failure in outer txn we want to log that in db), Per Item batch isolation ()
 - Propagation.Never (If any txn exist will throw IllegalTransactionStateException, run outside txn)
   - Use case ---> If annotation used at class level and we want any of method of that class to be non transaction (in other word to put some boundary)
 - Propagation.Mandatory (join existing if not throw error IllegalTransactionStateException)
   - Use case ---> used for helper function example when transferring balance if want to record ledger we can mark record ledger function mandatory propagation.
- Propagation.Nested (If transaction exist then create a savepoint if not then create new transaction)
  - Use case ---> when processing batch operation like inserting Customer,Address and preferences if some issue comes at record number 40 only record 40 will be rollback rest of the 39 record will be comitted
- Propagation.Not_Supported
- Propagation.Supports
 # Isolation
