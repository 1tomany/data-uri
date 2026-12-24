# data-uri

## Project overview

data-uri is a PHP library to convert data URIs, files, URLs, base64 encoded data, and text into temporary files represented by a lightweight value object. It includes a Symfony bundle for autowiring, serialization, and console usage, but can be used without the Symfony framework.

This is a library used by other applications. Changes to the interfaces, `DataDecoder` methods, `FileType` cases, and exceptions can break them.

## Commands

Use the commands below to analyze the codebase before and after making changes to it.

| Task                         | Command         |
| ---------------------------- | --------------- |
| Fix, lint, analyze, and test | `composer flat` |
| Fix code styles              | `composer fix`  |
| Run static analysis          | `composer stan` |
| Run automated tests          | `composer test` |

## Structure

| Path                    | Purpose                                                       |
| ----------------------- | ------------------------------------------------------------- |
| `src/DataDecoder.php`   | Decodes data into temporary files                             |
| `src/DataUriBundle.php` | Symfony service definitions                                   |
| `src/Command`           | Console command to encode a file as a data URI                |
| `src/Contract`          | Interfaces for temporary files and exceptions, and `FileType` |
| `src/Exception`         | Exceptions thrown by the library                              |
| `src/Helper`            | File name generation and normalization                        |
| `src/Record`            | Temporary file value object                                   |
| `src/Serializer`        | Symfony normalizer and denormalizer for temporary files       |
| `translations`          | Messages generated from the `FileType` names                  |
| `data/files`            | Sample files used by the tests and examples                   |
| `examples`              | Runnable examples                                             |

### Architecture

Every method in `DataDecoder` ends in `decode()`, which writes the data to a temporary file and returns a `TemporaryFile`. The file is deleted when that object is destructed unless `detach()` is called.

- Add `#[\NoDiscard]` to any method in `DataDecoder` that returns a temporary file because the file is deleted if the object is not used.
- `decode()` ignores the MIME type declared in a data URI. The type is detected from the file when `$type` is `null`, but an empty string resolves to `FileType::Other`.
- Files with a provided or resolved name are written to their own randomly named directory, called the base, to avoid collisions. Files with a generated name do not have one.
- Throw a `DomainException` when an argument is invalid and a `RuntimeException` when an operation fails. Catch exceptions from Symfony components and rethrow them as an exception that implements `ExceptionInterface`, with the original exception as the previous one.
- Services are not autowired or autoconfigured. Define them, their arguments, and their tags in `DataUriBundle::loadExtension()`.

### Adding a file type

1. Add the case to `FileType`. The name and extension are derived from it.
2. Add its MIME types to `createFromType()` and `getFormat()`.
3. Add it to the `isAudio()`, `isBinary()`, `isDocument()`, `isImage()`, and `isText()` methods that apply, and to their `@phpstan-assert-if-true` annotations.
4. Add an `is<Type>()` method.
5. Add it to the data providers in `FileTypeTest` and write a test for the `is<Type>()` method.

## Code

- Write a comment only for what the code can't say, such as a reason, a reference to a spec or a non-obvious constraint. Don't narrate the code. Docblock comments for static analysis or serialization are fine, however.
- Fix a bug by writing a test that reproduces it first.
- Keep the diff to what the task needs: no unrelated renames, reformatting or refactoring.
- Update `README.md` when the public API changes.

## Static analysis

We use PHPStan as our static analysis tool and aim for 100% compliance on the `max` setting.

## Automated tests

We use PHPUnit for our automated testing. We never aim for 100% test coverage, however, having unit tests for easily testable components is nice.

Tests mirror the structure of `src`. Each test class has the `UnitTests` group. Those in a subdirectory also have a group with the name of the module being tested, like `SerializerTests`. Tests must never make a network request. Cast calls to `DataDecoder` methods to `(void)` when the returned object is not used, such as when expecting an exception.

## Changelog

Add any change that affects applications using this library to `CHANGELOG.md` under the version it will be released in.

## Commits

Do not commit any change to Git, that will be handled by the developer.
