### Current Status 

`June 06 2018` - Now have a full working minimal product.  A contract can be compiled, scaffolded, deployed to the network and monitored in just a few seconds from the command line.  The handlers are generated from the command line, using data taken from the event information in the contract's ABI.  The generated code includes the basic skeleton code needed to formulate a proper response and send it back to the contract for handling.

There is a task list that starts with taking care of some technical debt with LevelDB, stepping back and hooking in a proper data model that can grow with ezo.

#### Roadmap

Release 0.2.0 alpha is slated for late June.  In that release, ezo will be able to:

+ generate a skeleton ethereum oracle from a contract and a few commands
+ reduce oracle customization (in most use cases) to dealing with one piece of Python code in a generated handler
+ work with both WebSockets and HTTP providers
+ compile both Solidity and Vyper contracts

see Issues for more details