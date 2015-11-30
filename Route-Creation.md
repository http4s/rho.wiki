## The RhoService

The `RhoService` is the primary method for creating routes. Route creation is performed in the constructor using combinators defined in the rho package object.
```scala
/// src_inlined SimplePath core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```
## Combinators
The rho DSL defines helpers for creating path, query, and header rules which will match and/or extract data from the `Request`. All of these rules can be stored and used in the creation of more complex routes:
```scala
/// src_inlined ReusePath core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```

### Path rules
Path rules are concerned with defining the path portion of the route. Portions of the path can be matched or captured:
```scala
/// src_inlined PathCapture core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```
The entire rest of the path can be captured using the `*` rule:
```scala
/// src_inlined CaptureTail core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```

### Query rules
Query rules are captured in essentially the same manner as path rules:
```scala
/// src_inlined QueryCapture core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```
Of course you can use query capture rules with path capture rules:
```scala
/// src_inlined MultiCapture core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```

### Header rules
Headers work essentially the same as path and query rules:
```scala
/// src_inlined HeaderCapture core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```

## Result types
Status codes are not necessarily required: rho will accept anything with an `EntityEncoder`:
```scala
/// src_inlined ResultTypes core/src/test/scala/org/http4s/rhotest/ApiExamples.scala
/// end_src_inlined
```