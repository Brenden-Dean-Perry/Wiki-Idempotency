[← Idempotency](../README.md) | [← Previous: What counts as idempotent](01-What-Counts-as-Idempotent.md)

# Making operations idempotent

Start with the first technique that fits. They run from simplest to most general.

| Technique | Use it when |
| --- | --- |
| [1. Set the final state](#1-set-the-final-state) | The caller knows the result it wants |
| [2. Give each thing its own ID](#2-give-each-thing-its-own-id) | The operation creates something |
| [3. Check the version you expect](#3-check-the-version-you-expect) | The change depends on the current state, or requests may arrive late |
| [4. Use an idempotency key](#4-use-an-idempotency-key) | The operation is an action, such as a payment, that none of the above fits |

## 1. Set the final state

Ask for the result instead of the change:

| Not idempotent | Idempotent |
| --- | --- |
| Add 1 to the cart quantity | Set the cart quantity to 3 |
| Toggle notifications | Turn notifications on |

The trade-off is that the last writer wins. If two devices both read a quantity of 2 and both set it to 3, one of the additions is lost. Technique 3 detects that.

## 2. Give each thing its own ID

"Create an order" makes a new order each time. "Create order `A17`" can only succeed once, provided that the **caller** picks the ID and sends the same one when it retries:

```csharp
var orders = new Dictionary<string, string>();

Console.WriteLine(orders.TryAdd("A17", "2 coffees")); // True: created
Console.WriteLine(orders.TryAdd("A17", "2 coffees")); // False: already there
Console.WriteLine(orders.Count);                      // 1
```

If the server generated the ID, a retry would get a fresh one and look like a new order. In a database, a **unique constraint** (a rule that no two rows share a value) plays the part of `TryAdd`.

## 3. Check the version you expect

Store a version number that goes up with every change. The caller says which version it saw, and the update applies only if that is still the current one. This is a **conditional update**, also known as **optimistic concurrency control**.

```csharp
var account = new Account();

Console.WriteLine(account.TryDeposit(50, expectedVersion: 1)); // True
Console.WriteLine(account.TryDeposit(50, expectedVersion: 1)); // False: version is now 2
Console.WriteLine(account.Balance);                            // 50

class Account
{
    public decimal Balance { get; private set; }
    public int Version { get; private set; } = 1;

    public bool TryDeposit(decimal amount, int expectedVersion)
    {
        if (expectedVersion != Version) return false;
        Balance += amount;
        Version++;
        return true;
    }
}
```

The deposit is a relative change, yet repeating the request does nothing. A late duplicate is rejected for the same reason: it carries an old version.

The version check and the update must happen as one indivisible (**atomic**) step. Otherwise, two requests can both pass the check before either one writes. The example is safe only because it runs on a single thread. A database can do both in one conditional `UPDATE`.

The catch is that `False` is ambiguous. Either the caller's own first attempt succeeded, or somebody else changed the account. The balance alone may not reveal which, so the caller must not simply resend with the new version, because that could deposit twice. If the caller needs to know, record an ID with each deposit, or use technique 4.

## 4. Use an idempotency key

An **idempotency key** is a unique ID for one *intended action*. The caller creates it before the first attempt and sends it with every retry. The server remembers each key with its result, and answers a repeat from memory instead of doing the work again. In HTTP APIs, the key is commonly sent in an `Idempotency-Key` header.

It works like a coat check ticket: showing the same ticket twice doesn't get you two coats.

```csharp
var payments = new PaymentService(balance: 100);

Console.WriteLine(payments.Charge("key-1", 50)); // Charged 50, balance 50
Console.WriteLine(payments.Charge("key-1", 50)); // Charged 50, balance 50  (retry: saved result)
Console.WriteLine(payments.Charge("key-2", 50)); // Charged 50, balance 0   (new key: new charge)

class PaymentService(decimal balance)
{
    private readonly Dictionary<string, (decimal Amount, string Result)> _done = [];
    private readonly Lock _lock = new();

    public string Charge(string key, decimal amount)
    {
        lock (_lock)
        {
            if (_done.TryGetValue(key, out var saved))
            {
                return saved.Amount == amount
                    ? saved.Result
                    : throw new ArgumentException("Key was already used for a different request.");
            }

            balance -= amount;
            var result = $"Charged {amount}, balance {balance}";
            _done[key] = (amount, result);
            return result;
        }
    }
}
```

This in-memory version shows the logic, but it forgets every key when the process restarts. A real service keeps the keys in durable storage. Five details decide whether it actually works.

### One key per intention, not per attempt

A new key on each retry defeats the purpose, because every attempt looks new. Reusing a key for a second, separate purchase is just as wrong, because the purchase is silently skipped. Create the key when the user decides to act, for example when the checkout page opens.

The server can't infer this by comparing contents. Two identical requests may be a retry, or a customer who really wants to buy the same thing twice. Only the key tells them apart. The server should still reject a known key that arrives with *different* contents, as the code above does, because that signals a bug in the caller.

### Checking and recording must not be separable

Without the lock, two copies arriving together can both pass the check. This is a **race condition**, a bug that depends on timing:

| Time | Request 1 | Request 2 (same key) |
| --- | --- | --- |
| 1 | Is the key known? No | |
| 2 | | Is the key known? No |
| 3 | Charges 50 | |
| 4 | | Charges 50 again |

A `lock` works only inside one process. With several servers, let the shared database decide: insert the key into a column with a unique constraint *before* doing the work, so that only one request can claim it.

### The work and the key must be saved together

If the server crashes between the two, either order fails:

- **Work first, then key:** the charge happened but no key was saved, so the retry charges again.
- **Key first, then work:** the key was saved but the charge never happened, so the retry is told it is done.

The fix is to keep both in the same database and save them in one **transaction**, a group of changes that either all happen or none do.

### Effects outside your database need their own protection

A transaction can't undo an email or a call to another company's payment service. If you crash just after the call, you can't tell whether it happened, which is the original problem again, one level down.

The solution is also the same: pass an idempotency key to that service, derived from yours so that retries send the same one. If the service doesn't support keys or some way to look up earlier requests, a small chance of a duplicate or a missed action remains. You then have to choose which is worse.

### Decide what to remember, and for how long

- **Save final outcomes**, including definite failures such as "card declined". Don't save temporary failures that did no work, such as "server busy", or the retry can never succeed.
- **Keep keys longer than the longest possible retry.** Once a key is deleted, a late retry with it counts as a new request. If clients retry for up to a day, a one-hour limit is too short.

## Idempotency and "exactly once"

Message queues usually offer **at-least-once delivery**: a message is resent until the receiver confirms it, so nothing is lost but duplicates are possible. The same uncertainty about lost replies means that no protocol can guarantee that a message is *delivered* exactly once over a network that can lose messages.

What you can get is each message *taking effect* once:

> at-least-once delivery + idempotent processing = effectively once

Retries make sure that it happens. Idempotency makes sure that it doesn't happen again. The message's unique ID serves as the idempotency key.

## Testing it

Run the operation once and record the state. Run it again with the same input, and check that the state hasn't changed. Then cover the harder cases:

1. **Concurrent duplicates:** send the same request many times in parallel and check for a single effect.
2. **A crash partway through:** force a failure after each step, retry, and check that the work was done exactly once.
3. **A genuinely new request:** send identical contents with a new key, and check that it is *not* skipped.
