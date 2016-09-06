# Operation

```ruby
result = Operation.(params: params, **)
```

## auto_inject

## Result Object

The operation in Trailblazer 1.2 returns a `Result` object that is compatible with dry-matcher.

```ruby
result = Operation.(params: params, **)
```

## Endpoint

`Endpoint`s can be hooked to routes in the infrastructure framework (e.g. Rails or Hanami-router). The provide generic logic such as

* HTTP status/redirect/bodys for document APIs (similar to responders work in Rails).
* Serialize the outbound document using a configured representer (or serializer).