# Switch Statements

Odin's `switch` statements are very useful. Unlike C, an explicit `break` is not needed for each case statement.

```go
switch i {
case 0:
	r = 'A';
case 1:
	r = 'B';
case 2:
	r = 'X';
case 3:
	r = 'Y';
case: // default case
	panic("Unknown code");
}
```

## Switch value

Switches work on any type that can be comparable type, not just integers.

```go
switch msg {
case "hello":
	// handle
case "bye":
	// handle
case:
	// handle
}
```

## Omitted Expression

TODO: omitted expression

```go
digit_to_value :: proc(r: rune) -> int {
	switch {
	case '0' <= r && r <= '9':
		return int(c - '0');
	case 'a' <= r && r <= 'f':
		return int(c - 'a' + 10);
	case 'A' <= r && r <= 'F':
		return int(c - 'A' + 10);
	}
	return 16;
}
```


## Ranges

TODO: ranges

```go
digit_to_value :: proc(r: rune) -> int {
	switch r {
	case '0'...'9':
		return int(c - '0');
	case 'a'...'f':
		return int(c - 'a' + 10);
	case 'A'...'F':
		return int(c - 'A' + 10);
	}
	return 16;
}
```


## Break

TODO: break

## Fall Through

TODO: fallthrough

## Multiple Cases

TODO: multiple cases

## Type switch

TODO: Unions and value by pointer

```go
type_name :: proc(value: any) -> string {
	switch in value {
	case bool:
		return "bool";
	case int:
		return "int";
	case string: 
		return "string":
	}
	return "unknown";
}
```

```go
log_value :: proc(value: any) {
	switch v in value {
	case bool:
		log_bool(v);
	case int:
		log_int(v);
	case string: 
		log_string(v);
	}
	log_unknown(v);
}
```

