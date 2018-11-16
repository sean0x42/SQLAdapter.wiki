This guide will help you to get started with `SQLAdapter`. For in depth explanations about everything this library has to offer, check out the documentation (coming soon). You may also want to check out the [configuration guide](https://github.com/sean0x42/SQLAdapter/wiki/Configuration).

Throughout this guide, I'll be using the following example model, but you can use any model you like.

```java
import io.seanbailey.sqladapter.Model;

public class User extends Model {
  private String username;
  // ...
}
```

## Querying

Generating SQL queries is very simple, all you need to do is create an `SQLQuery` instance, then call chaining functions until you have your desired query. For example, you can retrieve all instances of your model like so:

```java
String sql = User.all().toString();
// SELECT * FROM users;
```

You can specify conditions with the `where` function, which takes a column name and then a value.

```java
String sql = User.where("username", "sean0x42").toString();
// SELECT * FROM users WHERE username = ?; ["sean0x42"]
```
