`SQLAdapter` comes with various configuration options that you can change when your program starts, or on the fly. For example, a common approach is to place configuration options in the main function of your application.

```java
import io.seanbailey.sqladapter.SQLAdapter;
import io.seanbailey.sqladapter.Verbosity;

// ...

public static void main(String[] args) {
  SQLAdapter.setVerbosity(Verbosity.SQL_ONLY);
  SQLAdapter.
}
```

## Verbosity

| Function                   | Default            | Version added | Deprecated |
|----------------------------|--------------------|---------------|------------|
| `#setVerbosity(Verbosity)` | `Verbosity.SILENT` | 1.0.0         | No         |

This option configures how much information is printed to stdout (or your configured output stream). If your just playing around with the library, I recommend setting this option to `Verbosity.SQL_ONLY`. 

 * `Verbosity.SILENT`: Will not attempt to print anything.
 * `Verbosity.SQL_ONLY`: Prints any generated SQL. This option is recommended to ensure that your generated SQL is valid.

