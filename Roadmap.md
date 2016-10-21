# Operation

```ruby
result = Operation.(params: params, **)
```

## Model/Contract

Both `model` and `contract` are *not* included per default. 

## Dependency Injection

`Operation` supports dependency injection and auto-injection.

```ruby
result = Operation.(params: params, "policy.create" => Comment::Policy::Create)
```

## auto_inject

`Operation` supports [auto_inject](https://github.com/dry-rb/dry-auto_inject).

```ruby
class Create < Trailblazer::Operation
  include AutoInject[:user_repository]
end
```

## Result Object

The operation in Trailblazer 1.2 returns a `Result` object that is compatible with dry-matcher.

```ruby
result = Operation.(params: params, **)
```

```ruby
res = matcher.(result) do |m|
  m.success do |v|
    "Yay: #{v}"
  end

  m.failure :not_found do |v|
    "Oops, not found: #{v}"
  end

  m.failure do |v|
    "Boo: #{v}"
  end
end
```

Standard `Case`s are provided.

## Endpoint

`Endpoint`s can be hooked to routes in the infrastructure framework (e.g. Rails or Hanami-router). The provide generic logic such as

* HTTP status/redirect/bodys for document APIs (similar to responders work in Rails).
* Serialize the outbound document using a configured representer (or serializer).

Goal of endpoints is to have generic handling code that is neither coupled to `Trailblazer::Operation` nor to a specific infrastructure framework.

## Transaction 

`Operation` integrates dry-transaction with a nice slim API for transactions in the operation.


# 2.0

## Deserializtion

Make it possible to separate deserialization and validation. Make deserializer a separate step that builds the virtual object graph, then run arbitrary validations on it.