`SQLAdapter` comes with various configuration options that you can change when your program starts, or on the fly. For example, a common approach is to place configuration options in the main function of your application.

```java
import io.seanbailey.sqladapter.Convention;
import io.seanbailey.sqladapter.SQLAdapter;
import io.seanbailey.sqladapter.Verbosity;

// ...

public static void main(String[] args) {
  SQLAdapter.setVerbosity(Verbosity.SQL_ONLY);
  SQLAdapter.setTableNamingConvention(Convention.SNAKE_CASE);
}
```

## Verbosity

| Function                   | Default            | Version added | Deprecated |
|----------------------------|--------------------|---------------|------------|
| `setVerbosity(Verbosity)` | `Verbosity.SILENT` | 1.0.0         | No         |

This option configures how much information is printed to stdout (or your configured output stream). If your just playing around with the library, I recommend setting this option to `Verbosity.SQL_ONLY`. 

 * `Verbosity.SILENT`: Will not attempt to print anything.
 * `Verbosity.SQL_ONLY`: Prints any generated SQL. This option is recommended to ensure that your generated SQL is valid.

## Table Naming Convention

| Function                               | Default                 | Version added | Deprecated |
|----------------------------------------|-------------------------|---------------|------------|
| `setTableNamingConvention(Convention)` | `Convention.SNAKE_CASE` | 1.0.0         | No         |

This option alters how the adapter should infer table names from class names. Note that this is not necessary if you specify table names in annotations.

 * `Convention.SNAKE_CASE`: Table names are written in snake_case.
 * `Convention.CAMEL_CASE`: Table names are written in CamelCase.
 * `Convention.KEBAB_CASE`: Table names are written in kebab-case.

## Column Naming Convention

| Function                                | Default                 | Version added | Deprecated |
|-----------------------------------------|-------------------------|---------------|------------|
| `setColumnNamingConvention(Convention)` | `Convention.SNAKE_CASE` | 1.0.0         | No         |

This option alters how the adapter should infer column names from field names. Note that this is not necessary if you specify column names in annotations.

 * `Convention.SNAKE_CASE`: Table names are written in snake_case.
 * `Convention.CAMEL_CASE`: Table names are written in CamelCase.
 * `Convention.KEBAB_CASE`: Table names are written in kebab-case.