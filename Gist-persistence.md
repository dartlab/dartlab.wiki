Here is how DartLab's experiences are saved on GitHub Gist.

# Files

Several files are saved on Gist:
- **index.html**: HTML file
- **style.css**: style sheets
- **main.dart**: Dart script
- **pubspec.yaml**: sample's dependencies and metadata
- **README.md**: sample's summary
- **.gitignore**: default `.gitignore` file for Dart project

## index.html

Sample's HTML content edited in DartLab:

```html
<h1>Hello World!</h1>
```

becomes fully-formed HTML file:

```html
<!DOCTYPE html>

<html>
<head>
  <script src="packages/browser/dart.js"></script>
  <script type="application/dart" src="main.dart" async></script>
  <link href="styles.css" rel="stylesheet" media="screen">
</head>
<body><h1>Hello World!</h1></body>
</html>
```

## pubspec.yaml

```yaml
name: hello_world
dependencies:
  browser: any
```

- `name`: identifier based on sample's name
- `dependencies`: sample's dependencies

## README.md

```md
# Hello World!

Created using [DartLab.org](http://dartlab.org).
```

Title is filled with sample's name.

## .gitignore

```
*.dart.js
*.js.deps
*.js.map
.buildlog
pubspec.lock

.pub/
.settings/
build/
packages
```

# Gist fields

The gist `description` field should be used to store and retrieve the sample's name, if any.

```
"description": "Hello World!",
```

# Examples

- https://gist.github.com/ggirou/73239b9204eaf6c375dd
