# Changelog

## 7.1.0

- Add the `#[\NoDiscard]` attribute to the `decode()`, `decodeBase64()`, `decodeText()`, and `fromMarkdown()` methods of `OneToMany\DataUri\DataDecoder`. PHP now triggers a warning when the returned object is not used, because the temporary file is deleted as soon as the object is destructed. Cast the call to `(void)` if this is intentional, such as when only validating data:

    ```php
    <?php

    (void) $dataDecoder->decode($data);
    ```

- Require version 8.2 or higher of the Symfony components. Previously, version 7.2 or higher was required.
- Change `OneToMany\DataUri\Command\EncodeFileCommand` to an invokable command that uses the `#[AsCommand]` attribute and no longer extends `Symfony\Component\Console\Command\Command`.
- Rename the `onetomany:data-uri:encode-file` command to `data-uri:encode-file`
- Fix `OneToMany\DataUri\Serializer\TemporaryFileNormalizer` throwing an exception when denormalizing plaintext that contains `data:`. A string is now only decoded as a data URI when it starts with `data:`.
