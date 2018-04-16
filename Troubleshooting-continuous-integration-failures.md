Collect obscure CI failures and how to identify/fix them.

## Error: Unable to start HTTP server. See debug log for details.

The test fails with this error and the log contents is only.

> 2018-04-16 20:41:06 Binding RPC on address ::1 port 16000                                             
> 2018-04-16 20:41:06 Binding RPC on address ::1 port 16000 failed.                                     
> 2018-04-16 20:41:06 Binding RPC on address 127.0.0.1 port 16000                                       
> 2018-04-16 20:41:06 Binding RPC on address 127.0.0.1 port 16000 failed.                               
> 2018-04-16 20:41:06 Unable to bind any endpoint for RPC server 

### Solution
Check for bitcoind (or other) zombie processes that are bound to the same port number and kill them.