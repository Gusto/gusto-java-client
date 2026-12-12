# BreakType

The type of break the rule requires. Currently `meal` or `rest`; more values may be added, so handle unrecognized values.

## Example Usage

```java
import com.gusto.embedded_api_v_2026_06_15.models.components.BreakType;

BreakType value = BreakType.MEAL;

// Open enum: use .of() to create instances from custom string values
BreakType custom = BreakType.of("custom_value");
```


## Values

| Name   | Value  |
| ------ | ------ |
| `MEAL` | meal   |
| `REST` | rest   |