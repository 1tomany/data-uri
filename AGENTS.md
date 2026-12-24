# AGENTS.md

`1tomany/data-uri` is a PHP library and Symfony bundle that converts data URIs, files, URLs, base64 data, and text into temporary files represented by a value object. See [README.md](README.md) for the public API.

## Project Layout

- `src/DataDecoder.php`: the entry point; every decode method ends in `decode()`
- `src/Record/TemporaryFile.php`: the value object returned by the decoder; deletes its file when destructed unless detached
- `src/Contract/`: public interfaces and the `FileType` enum
- `src/Exception/`: exceptions, all of which implement `Contract\Exception\ExceptionInterface`
- `src/Helper/FilenameHelper.php`: generates and normalizes file names
- `src/DataUriBundle.php`: registers the decoder, `src/Command/`, and `src/Serializer/` with Symfony
- `translations/`: messages generated from the `FileType` names
- `tests/`: PHPUnit tests that mirror `src/`
- `data/files/`: sample files used by the tests and examples

## Commands

```sh
composer install
composer fix    # Format with PHP CS Fixer
composer stan   # Analyze with PHPStan at the max level
composer test   # Run PHPUnit
composer flat   # Run all three; must pass before a change is complete
```

Run a single test with `vendor/bin/phpunit --filter testDecodingDataCanSetName`.

## Conventions

- Target PHP 8.5 and Symfony 8.2; the library must also work without the Symfony framework.
- Import functions and constants with `use function` and `use const`, but reference global classes inline (`\Stringable`).
- Use Yoda comparisons, trailing commas, and `#[\Override]` on implemented methods.
- Use precise PHPDoc types, such as `non-empty-string`, and document exceptions as `@throws <Class> when <reason>`.
- Throw only the library's own exceptions: `DomainException` for invalid input and `RuntimeException` for failed operations. Pass the original exception as `previous`.
- Name tests `test<Behavior>` and add `#[Group('UnitTests')]` to each test class.

## Things to Know

- `decode()` ignores the MIME type declared in a data URI. A `null` type is detected from the file; an empty string resolves to `FileType::Other`.
- Named files are written to their own random directory, the "base", to avoid collisions. Files with generated names have no base.
- A new `FileType` case requires updating `createFromType()`, `getFormat()`, the category methods (`isText()`, `isBinary()`, etc.) and their `@phpstan-assert-if-true` annotations, a new `is<Type>()` method, and the data providers in `FileTypeTest`.
- Update `README.md` when the public API changes.
