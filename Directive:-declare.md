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

To declare *constants*, which cannot be overwritten within the scope, simply add a `const` attribute to the tag.

This Dart code:
```dart
final myConst = 'immutable';
```

Becomes this Jael:

```html
<declare myConst='immutable' const />
```