# Idempotency

Press the call button for an elevator. Now press it four more times. One elevator is still coming, exactly as if you had pressed once.

An operation is **idempotent** when doing it several times has the same effect as doing it once. The elevator button is idempotent. A vending machine button is not: each paid press gives you another snack.

## The problem it solves

Programs that talk over a network often have to **retry**, meaning send the same request again, because they can't tell whether the first attempt worked. Suppose an app asks a server to charge a customer 50 dollars, and the reply never arrives:

```mermaid
sequenceDiagram
    participant App
    participant Server
    App->>Server: Charge 50 dollars
    Note over Server: Charge succeeds
    Server--xApp: Reply is lost
    Note over App: Did it work?
    App->>Server: Charge 50 dollars (retry)
```

From the app's side, a lost request and a lost reply look identical: silence. If it doesn't retry, the customer may never be charged. If it does, the customer may be charged twice. Idempotency removes the dilemma:

| | Server's handling of the retry | Total charged |
| --- | --- | --- |
| **Not idempotent** | Treats it as a new charge | 100 dollars |
| **Idempotent** | Recognizes it as the same charge | 50 dollars |

The app can now retry until it gets an answer, without risking a second charge.

## Where the idea comes from

The mathematician Benjamin Peirce introduced the word in 1870, from Latin *idem* (same) and *potent* (having power). He used it for algebraic elements that stay the same when multiplied by themselves, as 1 does: 1 × 1 = 1. Computing borrowed the term because failures make repetition unavoidable: messages get resent, jobs restart, and people double-click.

## A first example

A light with two controls shows the difference:

```csharp
var light = new Light();

light.TurnOn();
light.TurnOn();
Console.WriteLine(light.IsOn); // True: same as calling it once

light.Toggle();
light.Toggle();
Console.WriteLine(light.IsOn); // True: but calling it once would give False

class Light
{
    public bool IsOn { get; private set; }

    public void TurnOn() => IsOn = true;    // idempotent
    public void Toggle() => IsOn = !IsOn;   // not idempotent
}
```

- `TurnOn` names the **final state**. Once the light is on, there is nothing left to change.
- `Toggle` describes a **change relative to the current state**, so every call has a new effect.

That distinction, "make it so" versus "change it by", is the quickest way to judge whether an operation is idempotent.

## Pages

Read them in order. The first is enough if you only need to understand the term.

1. [What counts as idempotent](docs/01-What-Counts-as-Idempotent.md): the precise definition, HTTP methods, similar terms, and what idempotency does not promise
2. [Making operations idempotent](docs/02-Making-Operations-Idempotent.md): four techniques, including idempotency keys, and how to test the result
