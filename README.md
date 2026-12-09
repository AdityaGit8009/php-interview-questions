# PHP Interview Questions

## How do == and === differ?

Loose equality can convert operand types before comparison. Strict equality requires matching types and values. For objects, strict equality requires the same instance.

## When should you use isset or array_key_exists?

Use isset to check whether a key has a non-null value. Use array_key_exists when a present key containing null must be distinguished from a missing key.

## What does overriding a method allow?

A child class can specialize an inherited public or protected method while maintaining a compatible signature and visibility. A final method cannot be overridden.

## How does a generator save memory?

A function using yield can produce one value at a time. A consumer can iterate without first building an array containing every result.

## Why use a PDO transaction?

A transaction groups related database writes. With a transactional storage engine, commit applies the changes together and rollback discards pending changes.

## Practice

Design an update handler where a missing nickname means leave it unchanged and an explicit null means clear it. Explain how you distinguish the two inputs.

