Here is how DartLab's experiences are saved on GitHub Gist.

# Files

Four files are saved on Gist:
- **body.html**: HTML body content
- **style.css**: style sheets
- **main.dart**: Dart script
- **.metadata.json**: DartLab's metadata

## `.metadata.json` file

This file stores metadata used by DartLab. Here is an example of its content:

```json
{
  "origin": "dartlab.org",
  "url": "http://dartlab.org/#:gistId",
  "history": [
    "9aace131ee1c8027e06c",
    "7c210d0f19d9a15fd7cb"
  ]
}
```
- origin: origin identifier to know from where the gist was originally created.
- url: url template to get back to DartLab. _I expected to set the true url, but it's not possible to update a anonymous Gist_
- history: "commits" history, appended on each save with the previous Gist id.

> Note: I choosed to prefix the file name with a dot so the file is on top when viewed on Gist.

# Gist fields

The gist `description` field should be used to store and retrieve the sample's name, if any.

```
"description": "Hello World!",
```

# Examples

- https://gist.github.com/anonymous/d1d1d4274bc4a3bd2d57
- https://gist.github.com/anonymous/c839b9674de34ec37b41
