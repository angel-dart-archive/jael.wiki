Use a `declare` tag to *create* named variables within a block scope.
This is analogous to a variable declaration in Dart.

This Dart code:
```dart
var one = 1, two = 2, three = null;
```

Becomes this Jael:

```html
<declare one=1 two=2 three />
```