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


## Interview follow-ups

### When would you use a trait?

Use one to share a concrete method across classes with different parents. For example, several importers might reuse the same progress-reporting method.

### Can a trait replace an interface in a parameter declaration?

Use an interface when callers need a shared type. A class can implement that interface and use a trait to supply its method body.

### Two traits define log(). How can a class choose one?

Resolve the conflict in the trait use block with insteadof. Use as to give the other implementation a separate method name if both are needed.

### Which method wins when a class, trait and parent all define it?

The class's own method takes precedence over the imported trait method. The trait method takes precedence over an inherited method.

### What does `int|string` accept in a parameter declaration?

It specifies a union. Inside the function the value can have either declared type. Scalar coercion at the call site can affect which inputs are accepted.

### When would you declare Countable&Iterator instead?

An intersection requires the same object to satisfy both types. The function can then count it and call iterator methods.

### Does a nullable parameter automatically become optional?

No. A declaration such as ?string $name accepts null, but callers must supply the argument unless a default is provided.

### Which file controls strict scalar argument checking for a user-defined PHP function?

For a direct call, the calling file controls it with declare(strict_types=1). An int can still satisfy a float declaration in strict mode.

## Further reading

[PHP traits](https://www.php.net/manual/en/language.oop5.traits.php) · [PHP type declarations](https://www.php.net/types.declarations)
