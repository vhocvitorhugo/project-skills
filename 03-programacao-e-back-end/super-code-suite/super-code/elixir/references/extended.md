# Conteúdo modularizado

# ✅ — atom or struct errors (matchable, cheap)
{:error, :timeout}
{:error, %ValidationError{field: :email, reason: :invalid_format}}
```

```elixir
# ❌ Deep nesting of ok/error checks
case step1() do
  {:ok, a} ->
    case step2(a) do
      {:ok, b} ->
        case step3(b) do
          {:ok, c} -> {:ok, c}
          error -> error
        end
      error -> error
    end
  error -> error
end

# ✅
with {:ok, a} <- step1(),
     {:ok, b} <- step2(a),
     {:ok, c} <- step3(b) do
  {:ok, c}
else
  {:error, reason} -> {:error, reason}
end
```

---

## 5. Collections & Enum {#collections}

```elixir
# ❌ Multiple passes when one suffices
items
|> Enum.filter(&(&1.active))
|> Enum.map(&(&1.name))

# ✅ — for comprehension when filter + transform
for %{active: true, name: name} <- items, do: name
```

```elixir
# ❌ Enum.count for empty check (traverses whole list)
if Enum.count(list) == 0, do: :empty

# ✅
if Enum.empty?(list), do: :empty
# or pattern match:
case list do
  [] -> :empty
  _ -> :has_items
end
```

```elixir
# ❌ Building map with Enum.reduce when Map.new works
Enum.reduce(users, %{}, fn user, acc -> Map.put(acc, user.id, user) end)

# ✅
Map.new(users, &{&1.id, &1})
```

```elixir
# ❌ Enum on large dataset (eager — builds intermediate lists)
huge_list
|> Enum.map(&transform/1)
|> Enum.filter(&valid?/1)
|> Enum.take(10)

# ✅ — Stream for lazy evaluation
huge_list
|> Stream.map(&transform/1)
|> Stream.filter(&valid?/1)
|> Enum.take(10)
```

**Use `Stream` when chaining transforms on large/infinite collections. `Enum` for small or final step.**

---

## 6. Structs & Protocols {#structs}

```elixir
# ❌ Plain map for domain entities
user = %{name: "Alice", email: "a@b.com", age: 30}
# typo in key goes unnoticed: user.emaail

# ✅ — struct enforces keys
defmodule User do
  @enforce_keys [:name, :email]
  defstruct [:name, :email, age: 0]
end
user = %User{name: "Alice", email: "a@b.com"}
```

```elixir
# ❌ Protocol with only one implementation (over-abstraction)
defprotocol Renderable do
  def render(data)
end
defimpl Renderable, for: HtmlPage do ... end

# ✅ — just a function until you need polymorphism
def render(%HtmlPage{} = page), do: ...
```

```elixir
# ❌ Updating nested struct manually
updated = %{user | address: %{user.address | city: "NYC"}}

# ✅
updated = put_in(user.address.city, "NYC")
# or Kernel.update_in/3 for transforms
```

---

## 7. Anti-patterns specific to Elixir/Erlang {#antipatterns}

| Anti-pattern | Preferred |
|---|---|
| `spawn` without link/monitor | `Task.start_link` or `GenServer` |
| `try/catch` inside GenServer | let it crash; supervisor restarts |
| String error reasons | atom or struct errors |
| `Enum.count(x) == 0` | `Enum.empty?(x)` or `match?([], x)` |
| Mutable-style accumulator | `Enum.reduce` / recursion |
| `if/else` chain on data shape | multi-clause function + pattern match |
| Nested `case` for ok/error | `with` expression |
| `IO.inspect` left in prod | `Logger` with levels |
| Single-step pipe | direct function call |
| `Enum` on huge/infinite data | `Stream` |
| Raw PID passing | named processes / Registry |
| Boolean returns for success/fail | `{:ok, val}` / `{:error, reason}` tuples |
| `length(list) > 0` (O(n)) | pattern match `[_ | _]` |
| Shared mutable state via ETS without wrapper | GenServer or Agent as access layer |



## Limitations
- These are language-specific guidelines and do not cover overall architectural decisions.
- Over-compression might reduce readability; apply judgement.
