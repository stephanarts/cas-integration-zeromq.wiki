## Monitoring the local TicketRegistryProvider

```
CAS:type=TicketRegistry,provider='<port-number>'",ProviderId
```
The `ProviderId` is a unique identifier that is automatically generated when the TicketRegistry starts.
It serves as a method to find the local provider in a pool.

```
CAS:type=TicketRegistry,provider='<port-number>'",Size
```
The `Size` attribute lists the total number of tickets in the TicketRegistryProvider.

```
CAS:type=TicketRegistry,provider='<port-number>'",Stats['<method-name']
```
An attribute to measure the number of times a specific call to the TicketRegistryProvider has been made.
This value does not distinguish between successful calls and failures. If it was valid JSON-RPC, and the callname matches, it is counted.