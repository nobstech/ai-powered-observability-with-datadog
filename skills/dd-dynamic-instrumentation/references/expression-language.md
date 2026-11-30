# Dynamic Instrumentation Expression Language

The mini-language you write into probe fields. It gives read-only access to
method parameters, local variables, and nested object fields — but **cannot
call your methods or run arbitrary code** (no side effects). Official page:
https://docs.datadoghq.com/dynamic_instrumentation/expression-language/

## Where expressions go, and what each must return

| Probe field | Must evaluate to | Form |
|---|---|---|
| **Condition** (gate) | a **Boolean** | one expression, e.g. `len(discount_rules) > 500` |
| **Metric value** | a **number** | one expression, e.g. `len(items)` |
| **Span tag value** | **any type** | one expression, e.g. `len(discount_rules)` |
| **Log message template** | **text with `{expr}` slots** | static text; each `{ ... }` is interpolated, e.g. `rules={len(discount_rules)} subtotal={subtotal}` |

The condition-vs-template distinction is the thing to keep straight: a
**condition** is a single boolean that gates whether the probe fires at all; a
**template** is a log string with embedded `{expression}` slots, and each slot
can be any type.

## Variable & field access

| Form | Meaning | Example |
|---|---|---|
| `myVar` | Local variable or method parameter (bare name) | `discount_rules` |
| `obj.field` | Nested field via dot notation | `cart.customer_id`, `a.b.c` |
| `map[key]` | Map / dict access by key | `request.headers["Host"]` |
| `seq[i]` | Array / list access by index | `items[0]` |

Instance fields (including `private`) are accessible — expression-language
access is not restricted by normal visibility rules.

## Operators

- **Comparison:** `<` `>` `>=` `<=` `==` `!=` `instanceof`
- **Logical:** `&&` `||` `!`, and the function form `not(...)`
- **Null literal:** `null` (maps to `None` in Python, `nil` in Ruby)

Arithmetic operators (`+ - * /`) are **not** documented with examples — don't
rely on doing math in an expression beyond what `len()` and the built-ins give
you.

## Built-in functions

Reference data used in the doc's own examples:
`myString = "Hello, world!"`, `mySequence = [1, 2, 3, 4]`, `myMap = {"a": 1, "b": 2, "c": 3}`

### General
| Function | Meaning | Example → result |
|---|---|---|
| `isDefined(var)` | Variable exists / is in scope | `isDefined(myString)` → `true` |

### Strings
| Function | Meaning | Example → result |
|---|---|---|
| `len(s)` | Length | `len(myString)` → `13` |
| `isEmpty(s)` | `len(s) == 0` | `isEmpty(myString)` → `false` |
| `substring(s, start, end)` | Substring `[start, end)` | `substring(myString, 0, 2)` → `"He"` |
| `startsWith(s, lit)` | Prefix check | `startsWith(myString, "He")` → `true` |
| `endsWith(s, lit)` | Suffix check | `endsWith(myString, "rld!")` → `true` |
| `contains(s, lit)` | Substring / element presence | `contains(myString, "ll")` → `true` |
| `matches(s, regex)` | Regex match | `matches(myString, "^H.*!$")` → `true` |

### Collections
| Function | Meaning | Example → result |
|---|---|---|
| `len(c)` | Size | `len(mySequence)` → `4`; `len(myMap)` → `3` |
| `isEmpty(c)` | Emptiness | `isEmpty(mySequence)` → `false` |
| `c[i]` / `c[key]` | Indexed / keyed access | `mySequence[3]` → `4`; `myMap["b"]` → `2` |
| `any(c, {pred})` | At least one element matches | `any(mySequence, {@it > 2})` → `true` |
| `all(c, {pred})` | Every element matches | `all(mySequence, {@it > 2})` → `false` |
| `filter(c, {pred})` | Matching subset | `filter(mySequence, {@it > 1})` → `[2, 3, 4]` |

The predicate is a brace-delimited expression `{ ... }` evaluated per element;
reference the current element with the contextual variables below.

`count()`, `index()`, and `getmember()` are **not** documented — use `len()`
for size.

## Contextual (reference) variables

| Variable | Meaning | Available only… |
|---|---|---|
| `@return` | The method's return value | on a **method-level** probe |
| `@duration` | Method execution time, in **milliseconds** (float) | on a **method-level** probe |
| `@exception` | The uncaught exception the method exited with | on a **method-level** probe |
| `@it` | Current element in collection iteration | inside an `any`/`all`/`filter` predicate |
| `@key` | Current key in dict iteration | inside a predicate over a map |
| `@value` | Current value in dict iteration | inside a predicate over a map |

`@return`, `@duration`, `@exception` do **not** exist on a line-level probe
(one attached to a specific `file:line`) — only when the probe targets a whole
method/function.

## Gotchas

- **No method calls** on your objects. If you need a derived value, capture the
  raw variable and compute in the query layer instead.
- **`@duration` is milliseconds *here*, but nanoseconds in span queries.** In a
  probe expression `@duration` is the method time in ms (`@duration > 500` = 500
  ms). When you later verify in Datadog, `search_datadog_spans` duration filters
  and `aggregate_spans` computes treat `@duration` as **nanoseconds** (500 ms =
  `500000000`). Same token, two unit worlds — don't carry one into the other.
- A **condition** that doesn't reduce to a Boolean is invalid; a **metric
  value** that isn't numeric is invalid. Template `{...}` slots are unrestricted.
- `null` is `None`/`nil` — compare accordingly.
- Ruby reserves `@` for instance vars, so `@return`/`@duration`/`@exception`/
  `@it`/`@key`/`@value` collide with Ruby syntax there; check the Ruby enabling
  page if the target is Ruby.

## Copy-pasteable examples

```
userId == 12345                      # only for one user
localVar1.field1.field2 != 15        # nested field not equal
len(items) > 100                     # list larger than 100
len(discount_rules) > 500            # only the heavy-input path
@duration > 500                      # method slower than 500ms (method probe)
isDefined(@exception)                # only when the method threw (method probe)
isEmpty(@return)                     # only when it returned empty/blank
@duration > 10 && len(p.data) < 100  # slow AND small payload
!isEmpty(user.email) && not(contains(user.name, "abc"))
startsWith(user.name, "abc")
matches(user.name, "^H.*!$")
any(post.tags, {@it == "debugger"})  # any tag equals "debugger"
any(myMap, {@value > 2})             # any map value over threshold
request.headers["Host"]              # index into a map (log/tag value)
```

Log template with interpolation:
```
rules={len(discount_rules)} subtotal={subtotal} items={len(cart.items)}
```
