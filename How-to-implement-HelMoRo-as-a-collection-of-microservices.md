## Ground Rules
* The packages aren't allowed to have dependencies on each other. This reduces coupling to a minimum.
* Each package will be run as a microservice.
* To push to main, testing needs to be implemented.

---

## How to define a microservice:
* A service should be loosely coupled. It should have minimal dependence on other services. Any communication it does with other services should be over the exposed public interfaces (API, events, etc). Those interfaces also need to be designed to not expose internal details.

* A service should have high cohesion. Closely related functionality should stay together in the same service. This minimizes chattiness between services.

* A service should cover a single bounded context. A bounded context encapsulates internal details of a domain, including any domain specific models.

How big can a service be?:
* A service should be small enough that it serves a focused purpose. At the same time, it should big enough that it minimizes interservice communication.

## Asynchronous Workers
### Understanding idempotency
Jobs can fail, network transfers might fail, networks transfers might get resent before knowing if the job completed or not. This is why you should keep your jobs idempotent. Meaning, that there should be no negative impact from running a job more than once. The end result should be the same no matter if the job ran once or more than once.

### Idempotency through API Design
The first step to achieving idempotency is structuring the API around state, not actions.

**Example: Moving a Robot**
A poorly designed API might define movement as a relative command:
```
POST /robot/move
Body: { "dx": 5, "dy": 3 }
```

If the request is retried due to a network issue, the robot moves by the delta again, doubling the motion.
Instead, movement can be expressed in terms of absolute state:
```
PUT /robot/move
Body: { "x": 10, "y": 5, "z": 3 }
```

**Takeaway:** To ensure idempotency, design APIs that directly set the **end state**, not incremental changes.

**Example: Picking an Object**
A non-idempotent version might look like this:

```
POST /robot/pick
Body: { "object": "item-123" }
```

If the request is retried, the robot may try to pick the same object twice, leading to:

* Errors (if the object is already gone).
* Collisions (if the robot tries to move to what’s no longer there).

To make this idempotent, we introduce a task identifier:

```
POST /robot/pick
Body: { "object": "item-123" }
Header: id: "req-456"
```

The system checks if "req-456" has already been processed.
If the robot already picked the object, the request is ignored instead of repeating the action.

**Takeaway**: When an API modifies state in a non-reversible way (e.g. picking an object), **use a unique request ID** to track duplicate calls.

Best practices:
https://github.com/katopz/best-practices/blob/master/best-practices-for-building-a-microservice-architecture.md