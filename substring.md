```php
Twine\Str::substring( int $start [, int $length = null ] ) : Twine\Str
```
Return part of the string.

#### Parameters

| Parameter | Description                        |
| --------- | ---------------------------------- |
| `$start`  | Starting position of the substring |
| `$length` | Length of substring                |

#### Example

```php
$string = new Twine\Str('john pinkerton');

$string->substring(5, 4); // Returns 'pink'
```

#### Aliases

| Alias                      | For                             |
| -------------------------- | ------------------------------- |
| `Twine\Str::first($count)` | `$string->substring(0, $count)` |
| `Twine\Str::last($count)`  | `$string->substring(-$count)`   |