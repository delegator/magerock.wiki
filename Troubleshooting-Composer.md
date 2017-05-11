# Don't use the `-dev` versions of Composer.

  Unless you're trying to address a specific Composer bug you've personally encountered, the `-dev` versions of Composer are generally not worth the trouble. Try most recent "Stable" version of Composer first, then fall back on a `-dev` version if you think it's absolutely necessary.

# Do use a _stable_ version of Composer.

  You can find stable versions available for download on the [Composer Downloads][composer-downloads] page, under the "Manual Downloads" section. _Do not_ download the "Latest Snapshot"!

# Always use HTTPS-only repositories.

  If you have any dependencies that are resolved to download from plain HTTP sources, recent versions of Composer will forbid you from downloading those dependencies and/or just give up altogether. The best thing to do here is to ensure that all your repository URLs in `composer.json` file are HTTPS URLs.

  ```json
  {
      "repositories": [
          {
              "type": "composer",
              "url": "https://packages.delegator.com"
          }
      ]
  }
  ```

# FAQ

 - Q: How do I fix this error?

  ```sh-session
$ composer install

  [Composer\Downloader\TransportException]
    Your configuration does not allow connection to <site>. See
    https://getcomposer.org/doc/06-config.md#secure-http for details.
  ```

  A: Please see [the relevant tip above][https-only] about HTTPS dependencies.

 - Q: How do I fix this error?

  ```
$ composer install
Repository type is not registered: path
```

  A: Please see [the relevant tip above][version] about recent builds of Composer.

[composer-downloads]: https://getcomposer.org/download/
[https-only]: #always-use-https-only-repositories
[version]: #do-use-a-stable-version-of-composer
