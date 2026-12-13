# TypeScript

TypeScript language and library topics. Currently covers Effect, a library that puts errors and dependencies in a function's type.

## How to read this folder

- **Before:** nothing required.

## Files

- [effect.md](effect.md): the Effect library: the `Effect<Success, Error, Requirements>` type, expected errors vs defects, the constructors (`sync`, `try`, `promise`, `tryPromise`, `gen`, `fn`), and the two ways to run effects (generators and pipes). Read when: you need what an Effect is, how to wrap plain code in one, or how to compose effects.
