# Transactions
## Transaction type
The "transaction type" will allow you to aggregate transactions in the same response graph.
The different transaction types will appear in the drop down at the top of the screen.

## Transaction name
The "transaction name" will allow you to aggregate the transactions at another level.
The different transaction names will appear in the left sidebar, each transaction name will have, next to it, the percentage of time used for each transaction name of the same transaction type.

# Timers
Timers will only capture datas if they are inside a transaction, the datas will be visible as a different color in the response time graph.

# Trace entry
Trace entries will capture more data than timers and will be aggregated in the response time graph.
By default if a transaction is launched inside another transaction, the transaction will become a trace entry.
You could want to change this behavior in order to have your "unit a treatment" more visible, in that case you have to configure you transaction to be a new transaction if it is called inside another transaction.
(a unit a treatment: if you batch compute volume of houses, the volume of one house can be considered as a unit of treatment.)

