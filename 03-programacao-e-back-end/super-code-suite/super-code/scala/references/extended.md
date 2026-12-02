# Conteúdo modularizado


```scala
// ❌ (Scala 2) Implicit parameter with broad type
def query(sql: String)(implicit conn: Connection): ResultSet

// ✅ (Scala 3)
def query(sql: String)(using conn: Connection): ResultSet
```

```scala
// ❌ Importing implicits from everywhere
import com.lib.implicits._

// ✅ — import only what you need
import com.lib.given
// or specific: import com.lib.{given ExecutionContext}
```

---

## 6. Concurrency {#concurrency}

```scala
// ❌ Thread.sleep in production code
Thread.sleep(5000)

// ✅ — use scheduler / timer abstraction
import scala.concurrent.duration._
system.scheduler.scheduleOnce(5.seconds)(doWork())
```

```scala
// ❌ Blocking inside Future
Future {
  val result = blockingHttpCall() // starves thread pool
  process(result)
}

// ✅
Future {
  val result = blocking { blockingHttpCall() }
  process(result)
  // or use a dedicated blocking ExecutionContext
}
```

```scala
// ❌ Awaiting futures in a loop
for (f <- futures) Await.result(f, Duration.Inf)

// ✅
val all = Future.sequence(futures)
all.map(results => process(results))
```

**Prefer `Future.sequence`/`Future.traverse` over manual await loops.**

---

## 7. Anti-patterns specific to Scala {#antipatterns}

| Anti-pattern | Preferred |
|---|---|
| `.get` on Option/Try | `.getOrElse` / pattern match |
| `null` | `Option` |
| `isInstanceOf` + `asInstanceOf` | pattern matching |
| Implicit conversions (Scala 2) | extension methods (Scala 3) |
| `var` for accumulation | `val` + functional transforms |
| `return` keyword | last expression is the return value |
| Mutable collections by default | immutable collections |
| `Any` / `AnyRef` parameters | generics with type bounds |
| Deeply nested `for` comprehensions | break into named values |
| Tuple instead of case class | case class for anything with semantic meaning |
| `Await.result` in production | compose with `map`/`flatMap` |




## Limitations
- These are language-specific guidelines and do not cover overall architectural decisions.
- Over-compression might reduce readability; apply judgement.
