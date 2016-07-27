# Why?

Because separation. Magento modules installed by composer...
 - can be contained in the same repository as the project
 - are strongly versioned
 - are separated from theme files
 - are separated from other module files
 - are easily added, upgraded, and removed
 - have much less risk of being partially and improperly installed by project-level modman rules (which coincidentally match _some_ extension files)

# Installing modules from Magento Connect

 1. Visit https://packages.firegento.com/ and locate your desired module.
 2. In the root-level `composer.json`, under the `"require"` section, add the appropriate line containing your desired module and version.
    For example, if you wanted to install the `connect20/addthis_sharingtool` module, your composer.json line might look something like this:

    ```json
    "connect20/addthis_sharingtool": "2.3.0",
    ```
 3. Run `$ composer update`

# Installing paid modules from third-party vendors

 1. Create a directory under `third-party-extensions/` with the following naming convention: `vendorname/extensionname`
 2. Put extension files in your newly-created extension directory
 3. Write a `composer.json` file in that same directory from the following template:

  ```json
  {
    "name": "vendorname/extensionname",
    "type": "magento-module",
    "version": "0.0.1-dev",
    "license": "proprietary",
    "require": {
      "magento-hackathon/magento-composer-installer": "*"
    },
    "extra": {
      "map": [
        ["source/file/path", "destination/file/path"],
        ["another/source/file.txt", "another/destination/file.txt"]
      ]
    }
  }
  ```
 4. Add the appropriate line to the root-level `composer.json`
 5. Run `$ composer update`

# Installing custom modules

Same as the above "paid modules" instructions. Custom modules such as bespoke extensions, themes, etc. should be placed under the `packages/` directory (instead of the `third-party-extensions/` directory.

# See also

- [Make A Module Installable With Composer][make-module-installable], from the Magento Composer Installer documentation

[make-module-installable]: https://github.com/Cotya/magento-composer-installer/blob/3.0/doc/MakeAModuleInstallableWithComposer.md