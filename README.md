# Data URI Parser for PHP

This simple library allows you to easily convert a wide variety of data into a temporary file represented by a lightweight value object. It also includes Symfony bundle integration for autowiring, serialization, and console usage.

## Requirements

- PHP 8.5 or higher
- The `ctype`, `fileinfo`, and `mbstring` extensions
- Symfony 8.2 or higher components (installed by Composer)

## Installation

```sh
composer require 1tomany/data-uri
```

## Quick Start

```php
<?php

use OneToMany\DataUri\DataDecoder;

$file = new DataDecoder()->decode('data:text/plain,Hello%2C%20world%21', name: 'hello.txt');

echo $file->getName();   // hello.txt
echo $file->getFormat(); // text/plain
echo $file->getSize();   // 13
echo $file->read();      // Hello, world!
echo $file->toDataUri(); // data:text/plain;base64,SGVsbG8sIHdvcmxkIQ==
```

The temporary file is deleted when `$file` is destructed. See [Temporary Files](#temporary-files) to keep it.

## Decoding Data

The `OneToMany\DataUri\DataDecoder` class has four methods:

| Method                            | Use when the data is               |
| --------------------------------- | ---------------------------------- |
| [`decode()`](#decode)             | A data URI, file, or URL           |
| [`decodeBase64()`](#decodebase64) | Base64 encoded, but not a data URI |
| [`decodeText()`](#decodetext)     | Plaintext                          |
| [`fromMarkdown()`](#frommarkdown) | Markdown                           |

Each method returns an object that implements `OneToMany\DataUri\Contract\Record\TemporaryFileInterface`.

Files are written to a `1tomany-data-uri` directory inside the system's temporary directory. Pass a different root directory, which must be a writable absolute path, to the constructor to change this:

```php
$dataDecoder = new DataDecoder(rootDirectory: '/path/to/directory');
```

### `decode()`

Use this method when the type or source of the data is unknown. It accepts:

- A data URI defined in [RFC 2397](https://www.rfc-editor.org/rfc/rfc2397.html)
- A file from an accessible filesystem
- An HTTP or HTTPS URL

| Argument                              | Description                                                                               |
| ------------------------------------- | ----------------------------------------------------------------------------------------- |
| `mixed $data`                         | The data URI, file, or URL to decode. Must be a non-empty string or `\Stringable` object. |
| `string\|FileType\|null $type = null` | The type of the temporary file. Detected if `null`.                                       |
| `?string $name = null`                | The name of the temporary file. Resolved or generated if empty.                           |

> [!WARNING]
> `decode()` reads any local file or URL the PHP process can access. Validate untrusted input before passing it to this method.

#### Type Detection

When `$type` is `null`, the type is detected with the `mime_content_type()` function, except for files with an `.htm` or `.jpg` extension, which keep that extension. The MIME type declared in a data URI is not used.

Provide `$type` when a more specific type is needed. For example, `mime_content_type()` may return `text/plain` for Markdown or CSV files:

```php
use OneToMany\DataUri\Contract\Enum\FileType;

$file = $dataDecoder->decode('/path/to/notes', FileType::Markdown);
$file = $dataDecoder->decode('/path/to/notes', 'text/markdown');
```

Unrecognized types resolve to `FileType::Other`, which has the MIME type `application/octet-stream` and no extension.

#### File Names

Providing `$name` is useful for handling file uploads where the original filename is preferred over the random one PHP assigns. If it is empty, the name is taken from the file or URL path, and a random name is generated if that is not possible.

Names are normalized: characters other than ASCII letters, numbers, `@`, and `.` are replaced with hyphens, and the type's extension is appended if it is missing. For example, `hello_world.txt` becomes `hello-world.txt`.

### `decodeBase64()`

Use this method when the data is known to be base64 encoded but **not** encoded as a data URI.

| Argument                 | Description                   |
| ------------------------ | ----------------------------- |
| `?string $data`          | The base64 encoded string     |
| `string\|FileType $type` | The type of the data          |
| `?string $name = null`   | See [File Names](#file-names) |

```php
$file = $dataDecoder->decodeBase64('SGVsbG8sIHdvcmxkIQ==', 'text/plain', 'hello.txt');
```

### `decodeText()`

Use this method when the data is known to be plaintext. A `DomainException` is thrown if the type is not a text type.

| Argument                                 | Description                   |
| ---------------------------------------- | ----------------------------- |
| `?string $text`                          | The plaintext string          |
| `string\|FileType $type = FileType::Txt` | The type of the text          |
| `?string $name = null`                   | See [File Names](#file-names) |

```php
$file = $dataDecoder->decodeText('{"id": 10}', FileType::Json, 'data.json');
```

### `fromMarkdown()`

Use this method when the data is known to be Markdown. Leading and trailing whitespace is removed.

| Argument               | Description                   |
| ---------------------- | ----------------------------- |
| `?string $markdown`    | The Markdown string           |
| `?string $name = null` | See [File Names](#file-names) |

```php
$file = $dataDecoder->fromMarkdown('**Hello, world!**', 'hello.md');
```

## Temporary Files

| Method           | Description                                                                      |
| ---------------- | -------------------------------------------------------------------------------- |
| `getPath()`      | The absolute path of the file, also returned when cast to a string               |
| `getBase()`      | The directory created for a named file, or `null` if the name was generated      |
| `getName()`      | The name of the file                                                             |
| `getSize()`      | The size of the file in bytes                                                    |
| `getType()`      | The `FileType` of the file                                                       |
| `getExtension()` | The extension of the file's type, or `null` if it is unknown                     |
| `getFormat()`    | The MIME type of the file                                                        |
| `getHash()`      | The SHA-256 hash of the file                                                     |
| `getKey()`       | A key derived from the hash, base directory, and name, useful for object storage |
| `isEqual($file)` | `true` if both files have the same hash                                          |
| `isSame($file)`  | `true` if both files have the same hash and path                                 |
| `exists()`       | `true` if the file exists                                                        |
| `read()`         | The contents of the file                                                         |
| `toBase64()`     | The contents of the file encoded as base64                                       |
| `toDataUri()`    | The contents of the file encoded as a data URI                                   |
| `delete()`       | Deletes the file and its base directory                                          |
| `detach()`       | Makes the caller responsible for deleting the file                               |
| `isManaged()`    | `true` if the file is deleted when the object is destructed                      |

By default, the file and its base directory are deleted when the object is destructed. Call `detach()` to keep them:

```php
$path = $dataDecoder->decode('/path/to/file.pdf')->detach()->getPath();
```

After calling `detach()`, `delete()` has no effect.

> [!WARNING]
> Assign the returned object to a variable for as long as you need the file. Without `detach()`, chaining a method such as `getPath()` returns the path of a file that has already been deleted:
>
> ```php
> $path = $dataDecoder->decode('/path/to/file.pdf')->getPath();
>
> file_exists($path); // false
> ```

The `DataDecoder` methods use the `#[\NoDiscard]` attribute, so PHP triggers a warning if the returned object is not used. Cast the call to `(void)` if this is intentional.

## Error Handling

All exceptions thrown by this library implement `OneToMany\DataUri\Contract\Exception\ExceptionInterface`:

- `OneToMany\DataUri\Exception\DomainException` is thrown when an argument is invalid
- `OneToMany\DataUri\Exception\RuntimeException` is thrown when reading, writing, or deleting a file fails

## Symfony Integration

The package includes `OneToMany\DataUri\DataUriBundle`, which Symfony Flex enables automatically. If you do not use Flex, enable it in `config/bundles.php`:

```php
<?php

return [
    // ...
    OneToMany\DataUri\DataUriBundle::class => ['all' => true],
];
```

No bundle configuration is necessary.

### Autowiring

`DataDecoder` can be autowired without additional service configuration:

```php
<?php

use OneToMany\DataUri\DataDecoder;

final readonly class DecodeData
{
    public function __construct(
        private DataDecoder $dataDecoder,
    ) {
    }
}
```

### Serializer

The bundle registers `OneToMany\DataUri\Serializer\TemporaryFileNormalizer` with Symfony's Serializer component.

Properties with the type `TemporaryFileInterface` can be denormalized from a data URI, an HTTP or HTTPS URL, or a Symfony `File` or `UploadedFile` object. Any other string, including a file path, is treated as plaintext.

Temporary files are normalized to their name, size, and MIME type:

```json
{
  "name": "hello.txt",
  "size": 13,
  "format": "text/plain"
}
```

### Console

Use the `onetomany:data-uri:encode-file` command to output a file as a base64 encoded data URI:

```sh
php bin/console onetomany:data-uri:encode-file /path/to/file.png
```

## Examples

Run and inspect the [`decode.php`](examples/decode.php) file for more examples. Use the `--all` option to include examples that require network access.

```sh
php examples/decode.php [--all]
```

## Credits

- [Vic Cherubini](https://github.com/viccherubini), [1:N Labs, LLC](https://1tomany.com)

## License

[The MIT License](LICENSE)
