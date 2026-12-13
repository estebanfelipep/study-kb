- Resources
	- https://infinite.academind.com/courses/effect-fundamentals
		-  super good course about the fundamentals of effect 
	- https://github.com/estebanfelipep/effect-ts
		- This is a playground project where I set up a backend using Effect 

Effect is a really popular TypeScript library 

Unlike regular TypeScript the main benefit of Effect is that it treats errors and dependencies as first-class citizens. Meaning that instead of just knowing what a function receives and returns, you also know the error it can throw and the dependencies it needs. 

It is useful to understand an effect, which is this entity, a fundamental unit in the library, as a recipe. When you create an effect you're describing what needs to happen but the code doesn't execute right away. This is what allows an effect to wrap an effect with retry for example.

### The effect type
````
         ┌─── Represents the success type
         │        ┌─── Represents the error type
         │        │      ┌─── Represents required dependencies
         ▼        ▼      ▼
Effect<Success, Error, Requirements>
````

For the following example,  the effect described below: 
- returns a number when succeeded
- doesn't throw an expected error
- and doesn't have any dependencies 
````
Effect.Effect<number, never, never>
````

### Dealing with errors

There are two types of errors we deal with when working with Effect. 
- **Expected errors:** They are part of the effect type signature,  and they are errors we should account for in the code.
- **Unexpected errors:** These are also called defects. and they are not part of the effect type signature.  We should deal with them at the edge of the effect program (using `Effect.catchDefect` for example). 

To make it Effect-aware of error and error types, you can use tag errors: 

```` typescript
class NotFound extends Data.TaggedError("NotFound")<{
  readonly id: string;
}> {}
````

### Effect, sync, try, gen and fn: what each one is

`sync`, `try`, `gen` and `fn` are the **ways to build an effect value**. They answer two different questions: how do I bring plain code in, and how do I compose several effects.

For running code we have two options: running synchronous and asynchronous code. 
- synchronous
	- Effect.sync
		-  for synchronous code that is guaranteed to not throw an error (guaranteed to succeed)
	- Effect.try
		-  for synchronous code that may throw an error
- asynchronous
	- Effect.promise
		-  for asynchronous code that is guaranteed to not throw an error (guaranteed to succeed)
	- Effect.tryPromise
		-  for asynchronous code that may throw an error


#### Composing effects: gen

`Effect.gen` is what lets one generator combine many effects. Each `yield*` delegates to an effect and evaluates to its success value, and a failure stops the generator there. The whole generator is again one `Effect`.

#### Reusable functions: fn

`Effect.fn` is roughly `(args) => Effect.gen(...)` plus a tracing span named after the string and better stack traces (it records both where the function was defined and where it was called). The key difference from `gen`: `gen` is an effect, `fn` builds a function that returns one.

`sync`, `try`, `promise`, `tryPromise` and `gen` all return an `Effect` directly. `fn` is the exception: it returns a function, and only calling that function returns an `Effect`.

| Expression | What it is |
|---|---|
| `Effect.tryPromise(() => fetch(url))` | an `Effect` (a recipe) |
| `Effect.fn("loadConfig")(function* (raw) {...})` | a function `(raw) => Effect`, not an `Effect` |
| `loadConfig('{"port": 3000}')` | an `Effect` (a recipe), once the function is called |

So `yield* loadConfig` is a type error, because `loadConfig` is a function. It has to be called first: `yield* loadConfig(raw)`.

- Extra arguments after the generator pipe the result, e.g. `Effect.fn("x")(function* () {...}, Effect.retry(...))`.
- `Effect.fnUntraced` has the same shape without the tracing span.

#### Example

````ts
const loadConfig = Effect.fn("loadConfig")(function* (rawJson: string) {
  yield* Effect.sync(() => console.log("parsing config"))
  return yield* Effect.try({
    try: () => JSON.parse(rawJson),
    catch: () => new ConfigError(),
  })
})

// loadConfig is a function; each call gives a new Effect (a recipe)
const program = loadConfig('{"port": 3000}')
````

- `sync` logs: it cannot fail, so it adds nothing to the error type.
- `try` parses: a bad `raw` ends up as `ConfigError` in the error type.
- `fn` makes `loadConfig` callable with arguments and traces it as "loadConfig".

## Ways to run effects

### Generators

One way to run effects is to use [generator functions](https://www.youtube.com/watch?v=IJ6EgdiI_wU),  it's rather straightforward. We need to `yield*` all effects for them to be run and to return whatever they return: either the return value or the error. 

`Effect.gen(function* () {...})` is the generator form. It returns one `Effect`, and inside it `yield*` is what runs each effect:

- `yield* effect` evaluates to the effect's success value, so the code reads top to bottom like ordinary sync code.
- A plain `yield` would emit the effect object itself without running it. `yield*` delegates to the effect and gives back its result.
- If a `yield*`ed effect fails, the generator stops there and the failure becomes the failure of the whole effect.
- The error and requirements types of every `yield*`ed effect add up in the resulting `Effect<Success, Error, Requirements>`.

````ts
const program = Effect.gen(function* () {
  const raw = yield* readFile("config.json")   // Effect<string, ReadError>
  const config = yield* parseConfig(raw)       // Effect<Config, ParseError>
  return config.port                           // success: number
})
// program: Effect<number, ReadError | ParseError>
````

### Pipes

Another way to run effects is through pipes.

#### What a pipe accepts

A pipe accepts **functions that take the previous step's result**, and nothing else. Each function receives what the previous one returned:

````ts
x.pipe(f, g, h)   // means: h(g(f(x)))
````

A pipe isn't specific to Effect: `pipe(5, n => n + 1, n => n * 2)` works too. In an Effect pipe, the value flowing through is usually an Effect, so each step is usually shaped `Effect => Effect` (a function that takes an effect as an argument and returns an effect).

**In practice, an Effect pipe is a chain of `Effect => Effect` steps.**

- In theory, a pipe step can take and return anything, as long as it takes what the previous step returned.
- In an Effect pipe, the starting value is an Effect and every `Effect.*` operator takes an Effect and returns one, so the steps fit together.
- The common exception is a final step that leaves Effect, like `Effect.runPromise` (`Effect => Promise`).
- The extra arguments to `Effect.fn('name')(function* () {...}, ...)` have the same shape: `Effect => Effect` steps applied to the generator's result.

#### An Effect is a value, not a function

An Effect is an object that describes a computation (a recipe). It can't be called, so it can't be a pipe step:

````ts
effect.pipe(Effect.log('hi'))               // wrong: an Effect, not a function
effect.pipe(Effect.tap(Effect.log('hi')))   // right: tap turns it into a function
````

It behaves like a lazy function, though: nothing runs when it's created, a runtime (`runPromise`, `yield*`) runs it, and it can run many times. A Promise, by contrast, starts as soon as it's created. That's why `Effect.tryPromise` takes `try: () => fetch(...)`, a function, and not the Promise itself.

#### Operators turn things into pipe steps

Operators like `Effect.map`, `Effect.flatMap` and `Effect.catchTags`, called with only their configuration (data-last), return an `Effect => Effect` function ready for the pipe:

````ts
Effect.tap(Effect.log('hi'))   // returns: (self: Effect) => Effect
````

Their argument varies (a function, an Effect, a value or a config object), but the call always produces a pipe step. The same functions can be called data-first, `Effect.map(effect, f)`, and then they return an Effect directly, which doesn't go in a pipe.

**The pipe only takes functions, and operators are how you turn your Effects into those functions.**

#### Your own step functions need flatMap

A function like `(response: Response) => Effect<Json>` returns an Effect, but it **takes** a plain value. Put it straight in a pipe and it receives the whole Effect instead:

````ts
makeFetchCall(code).pipe(extractJson)                  // wrong: extractJson gets an Effect
makeFetchCall(code).pipe(Effect.flatMap(extractJson))  // right: flatMap passes the value inside
````

- A pipe step takes the previous result (usually an Effect).
- A function given to `flatMap` takes the **value inside** the Effect and returns an Effect.

Inside a pipe there's no variable holding the current value. The only way to get it is as the parameter of a function an operator calls for you:

````ts
Effect.tap(calendar => Effect.log(`Returning ${calendar.country}`))
````

**map vs flatMap:** both unwrap the value inside the Effect and hand it to your function. The difference is what your function returns:

| | Your function | What the operator does with the result |
|---|---|---|
| `Effect.map(f)` | value → **plain value** | wraps it back into an Effect |
| `Effect.flatMap(f)` | value → **Effect** | runs that Effect and uses its result ("flattens" it) |

````ts
Effect.map(calendar => successResponse({ body: calendar }))  // returns a plain object
Effect.flatMap(response => extractJson(response))            // returns an Effect
````

- Use `map` for a pure transformation that can't fail.
- Use `flatMap` when the next step is itself an Effect: it can fail, do I/O or log. Its errors join the pipe's error type.
- `map` with a function that returns an Effect gives you `Effect<Effect<...>>`, and the inner Effect never runs.

A plain arrow function in the pipe is neither: it receives the **whole Effect**, nothing unwraps it, and it must return an Effect itself:

````ts
calendar => successResponse({ body: calendar })              // wrong: `calendar` is the Effect,
                                                             // and it returns a plain object
Effect.map(calendar => successResponse({ body: calendar }))  // right: map unwraps and rewraps
````

#### Two tracks: success and failure

Think of the pipe as two tracks, success and failure. Each operator works on one track:

- map, tap, flatMap → run only on success
- tapError, mapError, catchTags → run only on failure

A failure skips every success-track operator until one that handles failures. Order matters: after `catchTags` has handled every error, the error type is `never` and a later `tapError` never fires.

#### Pipes and generators

A generator replaces only the **success-track** operators:

| Operator | Generator equivalent |
|---|---|
| `Effect.flatMap(f)` | `const b = yield* f(a)` |
| `Effect.map(f)` | `const b = f(yield* effect)` |
| `Effect.tap(f)` | `yield* f(a)` and then keep using `a` |
| `Effect.as(x)` | `yield* effect; return x` |
| `Effect.filterOrFail(...)` | `if (!ok) return yield* new MyError(...)` |

### Rule of thumb (generators vs pipes)

- sequential steps that depend on each other, or branching → generator
- short linear transforms of one Effect (map, mapError, catch, retry, timeout, annotate) → pipe


## Services

dependencies management 
TBD 

## Tests

TBD 