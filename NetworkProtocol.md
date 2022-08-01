## Network Protocol

Satviz uses TCP to transfer messages between producer and consumer bidirectionally. The actual protocol is trivially simple: individual Java objects are sent and received, each object type denoted by one identifier byte.

### Establishing the connection
 1. The producer tries to establish a TCP connection repeatedly, until the consumer accepts the connection.
 2. The producer sends an `offer` message, containing
   - the type of producer (live-solver or proof)
   - in case of solver: solver name
   - in case of solver: whether the producer waits with solving or not
   - in case of solver: an instance hash to check whether the consumer has the correct SAT instance
 3. The consumer sends a `start` message.

After this, the connection is considered open.

### Using the connection
 - The producer starts the solver or starts reading the proof and sends `clause add` or `clause delete` messages containing one clause each. Deleted clauses are only sent when proofs are used, as the IPASIR solver interface has no concept of deleted clauses.

### Terminating the connection
One of the following cases applies:
 - The producer fails or exits. It sends a `terminate other` message.
 - The producer finishes reading the proof. It sends a `terminate refute` message. 
 - The producer finishes solving the instance. It either sends a `terminate refute` message if the instance was unsatisfiable, or a `terminate solve` message with a satisfying variable assignment attached.
 - The consumer exits. It sends a `stop` message to the producer to shut it down.

After this, the connection is considered closed.