[← Idempotency](../README.md) | [Next: Making operations idempotent →](02-Making-Operations-Idempotent.md)

# What counts as idempotent

## The definition

In mathematics, a function $f$ is idempotent when, for every input $x$:

$$
f(f(x)) = f(x)
$$

In words: applying $f$ to its own result changes nothing. Absolute value is an example. The absolute value of −5 is 5, and the absolute value of 5 is still 5.

Most operations in software change stored data instead of returning a number. The definition still fits if you let $x$ be the **state** of the system (everything it currently has stored) and $f$ be the operation that turns the old state into a new one. Running the operation again on the new state must leave it as it is.

| Operation | Idempotent? | Why |
| --- | --- | --- |
| Set the price to 20 | Yes | The price is 20 however often you run it |
| Raise the price by 10% | No | Each run raises it again |
| Add a tag to a set of tags | Yes | A set holds each value at most once |
| Append a line to a log | No | Each run adds a line |
| Delete order 42 | Yes | Once it is gone, it stays gone |
| Delete the oldest order | No | Each run deletes a different order |

The last two rows show that the verb doesn't decide it. What matters is whether a repeat hits the **same target** and aims for the **same end state**.

## The effect must match, not the response

A repeated call may return something different and still be idempotent. Deleting an order over HTTP might look like this:

| Call | Response | State afterward |
| --- | --- | --- |
| `DELETE /orders/42` | `204 No Content` | Order 42 doesn't exist |
| `DELETE /orders/42` again | `404 Not Found` | Order 42 doesn't exist |

The responses differ, but the state is the same, so the operation is idempotent. Incidental effects, such as writing an access log entry for each request, don't count against it either. The question is whether the effect the caller *asked for* happens again.

Returning the same response is still helpful, because a retrying caller then needs no special handling for "already done".

## Idempotency in HTTP

HTTP defines which methods are meant to be idempotent, so that clients know what they can retry:

| Method | Idempotent? | Meaning |
| --- | --- | --- |
| `GET`, `HEAD`, `OPTIONS` | Yes | Only read |
| `PUT` | Yes | Replace the resource with this content |
| `DELETE` | Yes | Make the resource not exist |
| `POST` | Not guaranteed | Process this, often by creating something new |
| `PATCH` | Not guaranteed | Apply this change, which may be relative ("add 1") |

This is a contract, not something HTTP enforces. A server whose `GET` handler charges a card breaks the contract, and clients that trust the contract may still retry it. In the other direction, a server can choose to make a particular `POST` idempotent.

## Terms that are easy to confuse

| Term | Meaning | How it differs |
| --- | --- | --- |
| **Safe** (HTTP) | Intended only to read, not to change state | Every safe method is idempotent. `DELETE` is idempotent but not safe |
| **Deterministic** | Same input always gives the same output | `x + 1` is deterministic, but applying it twice gives `x + 2` |
| **Pure** | Deterministic, with no side effects | Calling a pure function again is harmless, but it may still fail $f(f(x)) = f(x)$, as `x + 1` does |
| **Commutative** | Order doesn't matter | "Add 5" and "add 3" can run in either order, but neither can be repeated safely |

The "pure" row exposes two ways of repeating. The mathematical definition feeds the *output* back in. A retry sends the *same request* again. Treating the operation as a function on state, as above, brings the two together: a pure function leaves the stored state untouched, so retrying a call to it is always harmless.

## What idempotency does not promise

### A sequence of idempotent steps may not be idempotent

Take two steps, starting from `x = 1` and `y = 0`. Each one is idempotent by itself:

- Step A: set `y` to the value of `x`
- Step B: set `x` to 5

| | `x` | `y` |
| --- | --- | --- |
| Start | 1 | 0 |
| After A, B | 5 | **1** |
| After A, B again | 5 | **5** |

The second run gives a different result because step A read a value that step B had changed. When you need to retry a whole workflow, check the workflow, not only its steps.

### A late duplicate can undo newer work

Idempotency covers repeats with nothing in between. Suppose a retry gets delayed:

1. Set the address to "Oak Street". This succeeds, but the reply is lost.
2. Set the address to "Elm Street". This succeeds.
3. The delayed retry of step 1 arrives, and the address is "Oak Street" again.

Setting an address is idempotent, yet the final value is wrong. The problem here is **ordering**, not repetition. The [version check](02-Making-Operations-Idempotent.md#3-check-the-version-you-expect) on the next page handles it.
