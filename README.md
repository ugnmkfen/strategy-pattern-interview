# Strategy Pattern Interview: The Questions You'll Actually Get, the Follow-Ups That Separate Candidates, and a 90-Minute Machine Coding Game Plan

Strategy pattern interviews almost never test whether you can recite the four participants. The interviewer hands you a checkout flow or a parking lot, watches whether you reach for the pattern for the right reason, then starts drilling: who picks the strategy, can it hold state, what happens when you chain discounts or fail over between payment gateways. That drill sequence is where most candidates lose the round, and it's what this article covers: the three standard questions with solid answers, the follow-up variants interviewers use to push further, a step-by-step plan for the machine coding round, and the two pattern comparisons (State, Template Method) that come up in almost every LLD loop.

> **Short on time?** If you want structured practice beyond reading articles, AlgoMonster includes a dedicated **Low-Level Design course** alongside its coding pattern templates and speedrun drills. There's a free plan worth testing first; Pro is currently listed around **$99/year** (shown at 50% off, no monthly option). 👉 [Check the current Pro plans and prices](https://algo.monster/subscribe?fpr=li69)

## Plans at a glance

| Plan | Price | Billing | What you get | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | n/a | Sample lessons, enough to see whether the text-and-template teaching style works for you | [Start with the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | ~$99/year at time of writing (listed at 50% off; prices move with sales) | Annual, no monthly plan | All Pro content: Low-Level Design, Core Patterns, Company Question Banks, AI Coding Interviews, Foundation, plus free updates | [See Pro Yearly on the subscribe page](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Varies; third-party trackers put the regular price near $459 earlier in 2026, flash promos have gone lower | One-time payment | Same Pro content and updates, no renewals to worry about | [Check today's Lifetime price](https://algo.monster/subscribe?fpr=li69) |

Two things to know before you pick: there is **no monthly plan** (full access means paying for at least a year up front), and AlgoMonster does not publish a refund policy. More on both in the FAQ.

## The gatekeeping question: when does this pattern even apply?

Interviewers often start by testing whether you know when *not* to use the pattern. The condition is simple: use Strategy when you need multiple algorithms that all follow the same interface, meaning same input and same output. Searching "smartphone" on Amazon works as an example: sorting by price, by popularity, or by rating all take the same query in and return the same list of products out. Different algorithms, identical contract.

Two situations where you should refuse the pattern:

- **Only the data differs, not the behavior.** If two "variants" just fill different fields, pass different parameters instead of building a class hierarchy. Reaching for Strategy here signals pattern fever.
- **The set of algorithms is small and stable.** For three behaviors that never change, an enum with a match/case or an if-elif-else block is more readable and more honest than a registry, an interface, and five classes.

A useful mental shortcut to say out loud: strategy == algorithm. If you can't name the algorithm being swapped, you probably don't need the pattern.

## Question 1: Who decides which strategy to use?

The wrong answer is "the context decides with an if-else on type." That puts selection logic inside the context class and violates the Single Responsibility Principle, since the context now handles both delegation and selection.

The standard answer: centralize selection in a **Factory or Strategy Registry**. `PricingStrategyFactory.getStrategy(vehicleType)` keeps a map from `VehicleType` to strategy instances and returns the right one. The logic stays in one place, and you can unit test selection without touching any pricing code. If selection is trivial, passing the strategy into the context's constructor via dependency injection is also acceptable, and saying so shows judgment rather than ceremony.

## Question 2: Can strategies hold state?

Yes, but you should generally avoid it, for two reasons: thread safety when strategies are shared across requests, and reusability. The answer has two tiers:

1. **Preferred:** pass everything the strategy needs as method parameters. The strategy stays stateless, so the same instance can serve any number of requests safely.
2. **Configuration state** like tax rates or API keys is fine if you inject it through the constructor and keep it immutable.

The trap answer interviewers listen for: storing request-specific data (current user, transaction ID) as an instance variable on a shared strategy. That's a concurrency bug waiting to happen, and naming it proactively scores points.

## Question 3: What if a strategy needs access to context data?

Three options, in order of preference:

1. **Pass the required data as method parameters.** Cleanest, because dependencies are explicit.
2. **Pass the entire context object.** Works, but couples the strategy to the context's internal structure.
3. **Use a callback interface** the context implements, similar to an observer.

The first two and a half options cover almost everything. Options two and three earn their keep only when the strategy genuinely needs to read or modify context state, and saying that condition out loud is what turns a canned answer into a design discussion.

## The follow-up chain: where candidates separate

Once the base pattern is on the board, good interviewers escalate. These four follow-ups come up repeatedly, and each one tests whether you know the pattern's boundaries.

**"Now the checkout applies a base price, then a discount, then tax."** A pure strategy handles one algorithm at a time, so this is a Decorator use case. You can also build a `CompositeStrategy` that holds a list of strategies and executes them in order, feeding each step's output to the next. If each step should decide whether to continue to the next handler, that's Chain of Responsibility.

**"The primary payment gateway is down; fall back to the backup."** Wrap the strategies in a `FallbackPaymentStrategy` that tries the first one, catches the exception, and moves to the next. The context stays untouched while retry logic lives inside the wrapper, which is Proxy or Decorator behavior combined with Strategy. The key phrase to say: the context doesn't know fallback exists.

**"Pricing depends on vehicle type, time of day, AND loyalty tier."** The naive route, one composite class per combination (`LoyaltyCarWeekendPricing`, `LoyaltyTruckWeekendPricing`...), explodes combinatorially. The better answer: use a factory or builder to assemble a Decorator chain at runtime, with `BasePricingStrategy` wrapped by `LoyaltyDiscountDecorator` wrapped by `PeakHourSurchargeDecorator`. This demonstrates composing patterns rather than memorizing one.

**"Add feature X, which means changing the strategy interface."** Acknowledge it as a design trade-off. If backward compatibility matters, wrap old strategies in an Adapter. If all strategies are under your control, updating the interface is cleaner. Interviewers ask this to see whether you panic or reason about cost.

## The machine coding round: a workable 90-minute plan

LLD machine coding rounds usually give you 90 minutes, and Strategy questions appear constantly. A sequence that holds up under pressure:

1. **Define the interface first.** Nail down the Strategy interface and method signatures before writing any concrete class. The interface determines what data flows between context and strategies; get it wrong and you'll refactor everything repeatedly. This is the single highest-leverage decision in the round.
2. **Implement one flow end-to-end.** Pick the simplest case (flat-rate pricing, credit card payment) and make it fully work before adding anything else. Parallel-building all strategies is how people end up with five half-finished classes and zero running code.
3. **Demonstrate extensibility explicitly.** Add one more strategy without touching existing code, and narrate it: "Notice I am not changing ParkingTicket or the other pricing classes, demonstrating OCP." Interviewers listen for exactly that awareness.
4. **Put edge cases inside the strategies.** What if duration is zero or negative? What if a gateway times out? Handle those in the concrete strategy classes, keep the context agnostic to strategy-specific failures, and define a common exception hierarchy they all throw.

Three gotchas to avoid under time pressure: don't leave type-based selection conditionals in the context; don't let strategies call each other (if StrategyA needs StrategyB, you actually wanted Chain of Responsibility or a Mediator); and don't forget null handling, either throw when no strategy matches or fall back to a NullObject default.

If you want to drill this format against timed problems rather than inventing your own, the AlgoMonster low-level design course covers exactly this round type, with a free tier to sample first. 👉 [See what the LLD course and Pro plans include](https://algo.monster/subscribe?fpr=li69)

## Strategy vs State vs Template Method

These comparisons are near-guaranteed in an LLD interview, and the distinctions are precise.

**Strategy vs State.** Both look identical in a UML diagram, but they answer different questions. Strategy encapsulates *how* something is done: interchangeable algorithms working toward the same goal, with strategies usually holding no reference back to the context. State encapsulates *what* the object currently is: behavior driven by internal state, with State objects tightly coupled to the context, holding a reverse reference, and able to change the context's state themselves. Swapping a payment method on a `PaymentProcessor` is Strategy; a `GameCharacter` moving between Idle, Running, and Jumping is State. The one-line discriminator: **a State object can change the context's own state; a Strategy typically cannot.**

**Strategy vs Template Method.** Both achieve the Open/Closed Principle, but through different mechanisms:

| Aspect | Strategy | Template Method |
| --- | --- | --- |
| Mechanism | Composition (has-a) | Inheritance (is-a) |
| Runtime flexibility | Swap via `setStrategy()` anytime | Fixed at instantiation |
| Coupling | Loose, depends on an interface | Tighter, subclass depends on parent |
| Best when | The entire algorithm varies | Structure is fixed, individual steps vary |

The parking lot makes a great dual example. A `FeeCalculator` holding a `FeeStrategy` (hourly, daily, monthly) fits Strategy, because the whole calculation changes and monthly billing doesn't even look at duration. A `ParkingTicket.calculateFee()` that always runs "get duration, apply base rate, apply discount, add tax," with subclasses overriding only `getBaseRate()` and `applyDiscount()`, fits Template Method. A quote you can adapt on the spot: "For discount strategies where the entire calculation varies, I'd use Strategy. For a document export where the steps are fixed but file formats differ, I'd use Template Method."

One practical note: Strategy shows up far more often in LLD interviews because it's more flexible and aligns with composition over inheritance. You can combine both (a Template Method step internally using a Strategy), but only justify that when the domain genuinely has two levels of variation.

## Where the pattern shows up in real questions

Four scenarios cover most LLD loops:

- **Payment systems.** The setup prompt is always the same: a `PaymentProcessor` with an if-elif-else per method. Name the three sins it commits: it violates OCP (adding Apple Pay means opening the class), violates SRP (the class knows card numbers, PayPal emails, and wallet addresses), and couples the processor to every payment detail. Then refactor into a `PaymentStrategy` interface with `CreditCardPayment`, `PayPalPayment`, and `CryptoPayment` classes, and delegate.
- **Parking lot design.** One of the most common LLD questions, often with a twist: assign spots by `NearestParkingStrategy` (closest to the exit) or `MostFreeSpotsParkingStrategy` (spread vehicles across floors). Same interface, different algorithms, textbook Strategy.
- **E-commerce search.** A `SearchStrategy` interface with `RatingStrategy`, `PopularityStrategy`, and a registry that maps a context value to the right strategy. When the interviewer says "add latest-products-first," you register `LatestProductsStrategy` and touch nothing else, which keeps the blast radius small.
- **Food delivery ranking.** Sort restaurants by price, rating, or popularity, and expect a curveball like "rank by how many times a specific dish got five stars." The pattern's payoff is that adding the new ranking is one new class.

The maintenance argument is worth stating in the round: it's easier to read, test, and debug three or four independent 500-line strategy classes than one 2,000-line class, and developers spend roughly 80% of their time on exactly those tasks.

## FAQ

**Is there a structured way to practice for LLD rounds specifically?**
Yes. AlgoMonster's Pro content includes a Low-Level Design course built for non-algorithm rounds, plus around 48 reusable coding templates, a flowchart that maps any problem to its pattern, a curated set of 300 problems, speedrun drills, an AI assistant for when you're stuck at 11pm, and a Discord community. It's built around recognizing repeating patterns rather than grinding 3,000 random problems.

**What does Pro cost, and is there a monthly option?**
No monthly plan exists. The pricing page listed the yearly plan at $99 (shown at 50% off) as of October 2026, though AlgoMonster's own blog has quoted $119 elsewhere, and prices shift with seasonal sales, so treat the live page as the source of truth. Lifetime has no fixed list price; a March 2026 third-party breakdown put it around $459, and past flash promos have dropped it well below that.

**Can I get a refund if I change my mind?**
There's no published refund policy. Users on AlgoMonster's own forum report that cancelling a yearly plan stops only the next billing period and doesn't refund the charge already taken. One user did get a refund by emailing `support@algo.monster`; another reported that address never replied. Two ways to protect yourself: prefer **Lifetime** (one payment, no renewal to surprise you), or if you buy Yearly, set a calendar reminder a week before the renewal date.

**When should I just skip the pattern entirely?**
When only data differs (pass parameters), when you have a couple of simple algorithms that won't change (use a conditional), when there's only one algorithm with no plans to add more, or in extremely hot loops where the delegation overhead matters. Admitting this in an interview reads as maturity, not weakness.

## Bottom line

If your interview is close and you want timed, structured drills for both coding patterns and LLD machine coding rounds, Pro covers it in one subscription; the free plan is genuinely usable for testing whether the format suits you before paying for a year. When you do buy, Lifetime removes the renewal-surprise risk entirely, and Yearly is fine if you set a reminder before it renews. 👉 [Compare the plans and current prices on AlgoMonster](https://algo.monster/subscribe?fpr=li69)

And for the interview itself, the compression of everything above: define the interface first, keep strategies stateless and selection centralized, narrate OCP when you extend without modifying, and know exactly where Strategy ends and Decorator, State, and Template Method begin.
