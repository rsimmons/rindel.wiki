# Syntax and Semantics

## Types and Temporality

Values are of different kinds of temporality, which will we abbreviate "tempo". The possible temporalities are:
- constant
- step stream - conceptually value "exists" at all points in time, changing with distinct jumps. usually known as "behaviors" or "signals" in the FRP literature
- event stream - conceptually value only "exists" at specific (countable) points in time. in the FRP literature, the name "event" is often used to refer to an entire stream of events

We do **not** support a notion of fully-continuously-varying values, unlike some FRP systems.

The type system (strings, numbers, etc.) is independent of the kinds of temporality. The type system should probably be a thin layer on top of the underlying JS type system, for simplicity, performance, and interoperability with plain JS.

We can refer to a combination of temporality plus type as a "tempotype". Examples of tempotypes are "boolean step stream", "string event stream", "number constant".

## Functions

Our "functions" have different meaning than normal languages. In the general case, they map streams to streams. In some FRP literature these are known as "signal functions".

We might use the `proc` keyword to define them, short for "process", to distinguish them from functions found in other languages. Other synonyms we might casually use for functions are: box, node, network (if defined in terms of combining other functions).

We will probably do type inference at compile time. Until that's in place, incorrectly typed programs can just assert/crash.

Just as functions may require certain arguments to be of certain types, they may also require arguments to be of certain temporality, including constant. The `+` function naturally work on any combination of constant and step-stream arguments, but not naturally on event-streams.

I'm leaning towards all functions being "pure" in the sense that their outputs are perfectly determined by their inputs. i.e. no hidden side effects or i/o. Note that this doesn't mean functions are stateless; `integral` is stateful but pure. `+` is stateless and pure.

## Notions of Time

A stream value (step or event) is defined, or "starts", at some time forward. Similarly, functions are activated/called/invoked/started at some time, and "run" for some time.

The step-changes or events of a stream value each have a timestamp. These start at 0 and increase monotonically, defining a sort of "local time" for that stream value.

Not all stream values and functions start when the program first starts. They may dynamically created after the program has started. So the "local time" of different streams may be offset from one another. Furthermore, the "local time" of streams does not need to have any relation to real-world time. We could run a program in "fast forward" or "slow motion" relative to real time, if we wanted. Unless the program explicitly takes wall-clock-time as an input, it won't run any differently; same inputs, same outputs.

When a function is invoked/starts, it "views" its input streams only from that point forward. It can't look back in time at the history of its input streams. It has a "relative" view of its input streams; as far as it knows, they started when it started. So say we have F that takes stream A as input and outputs stream B. If F starts at time t measured relative to stream A, then time t in stream A will correspond to time 0 of stream B. This means that the compiler/runtime does some tracking of "start times" and shifting of time values passed to function implementations to maintain this relative view.

## Function Application Syntax

We intentionally choose the function application syntax `f(a, b)` typically found in imperative languages instead of `f a b` typically found in declarative/functional languages, despite that fact that our language is declarative.

It is my humble opinion that the imperative-style syntax is inherently more readable, since the function name is clearly distinguished from the parameter expressions, and that this improvement in readability outweighs the benefit of allowing partial application. I see partial application as a sort of "cute trick" that's more confusing than it's worth. It only works with a prefix of the argument list, and gets translated to a lambda abstraction by compilers anyways.

## Push vs Pull

There are two general techniques for implementing FRP systems, "push" and "pull" (or both combined), as outlined in [Push-pull functional reactive programming](http://conal.net/papers/push-pull-frp/). In some cases this can just be viewed as an implementation detail, but it can also have implications for the semantics of the language.

Our design is based on a "push" model. This means that updates (step value changes and events) are "pushed" forward to downstream functions. A "pull" model can potentially save work by avoiding computing values that aren't needed (a sort of laziness), but also seems to introduce the potential for time and space leaks. A "pull" model is also necessary if one allows the notion of continuously-changing value streams, but we don't allow those. There are strong arguments for both approaches, but ultimately a push-based implementation seemed simpler and more robust to us.

## Sampling Rates

The `integral` function brings up interesting semantic questions and deserves special attention. How does it decide at what "sampling rate" to integrate? Should its output a continuous or step value?

First of all, we reject the notion of continuously-varying values for our language, so the output value of `integral` must have step-stream temporality.

What about the the "sampling rate"? We reject the idea of having some sort of hard-coded global tick time or sampling rate. Instead, the definition of the `integral` function or its inputs must determine the rate/points it chooses to sample its argument, and update its output at. There are multiple options, and we can define built-in functions to implement each of them if we want:

**LEFT OFF HERE**
- sample at each input change, update output at each input change. generally bad idea
- sample at fixed rate determined by constant argument
- sample at points in time determined by extra event-stream argument

# Design TODOs

- what are semantics of applying a step-stream function value? I have notes on this somewhere, need to make sure it makes sense
- syntax for procs that return event-streams?
- ```on CONDITION become NEWEXPR```
 - could we change syntax drastically so as to group all the conditions/newexprs together rather than having them be listed randomly with bindings?
 - Is it OK to allow CONDITION to be a stepwise bool stream? (not just an event stream?) Seems OK.
 - If CONDITION is an event-stream-valued expression, can we add syntax to allow binding the event-value to a name?
 - It seems like current proc must be completely "deactivated"? If so, how do we handle NEWEXPR referring to names defined in the same proc? It is safe only to "sample" the current values of streams, but what do we do syntax-wise? It seems like we can have a sample() function but since its such a common case, should we have special syntax?

# References

- [Functional Reactive Animation](http://conal.net/papers/icfp97/)
- [Push-pull functional reactive programming](http://conal.net/papers/push-pull-frp/)
- [Keeping Calm in the Face of Change](http://www.cs.nott.ac.uk/~nhn/Publications/hosc2011.pdf)