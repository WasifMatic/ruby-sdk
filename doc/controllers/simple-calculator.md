# Simple Calculator

```ruby
simple_calculator_api = client.simple_calculator
```

## Class Name

`SimpleCalculatorApi`


# Calculate

Calculates the expression using the specified operation.

```ruby
def calculate(operation,
              x,
              y)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operation` | [`OperationType`](../../doc/models/operation-type.md) | Template, Required | The operator to apply on the variables |
| `x` | `Float` | Query, Required | The LHS value |
| `y` | `Float` | Query, Required | The RHS value |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `Float`.

## Example Usage

```ruby
operation = OperationType::SUM

x = 222.14

y = 165.14

result = simple_calculator_api.calculate(
  operation,
  x,
  y
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

