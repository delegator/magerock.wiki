Welcome to the Magerock wiki!

# Useful links

Looking for `modman`? Magerock projects use `composer` to accomplish module symlinking goals. We prefer using the `"map"` section of `composer.json` instead of using a `modman` file. For more information, please see:
 - Magento-composer-installer [package mappings documentation][package-mappings]

# FAQs

 - **Q:** This project structure is, uh... What the heck are you people thinking?!?

  **A:** Magerock is intended for large Magento projects with many distinct modules. We believe that a "standard" git repo (you know, the "simple" flow where you just dump everything together on top of the core?) is absolutely the wrong choice for Magento projects.

***

 - **Q:** How do you even install extensions on this thing?

  **A:** Please visit [our detailed module workflow rationale and walkthrough page][module-workflow]. It explains how to:

    - Install Magento Connect extensions using composer
    - Install paid extensions from third-party vendors

***

 - **Q:** I updated the `"map"` section of my module, and I ran `$ composer update`, but the symlinks didn't change and the `composer.lock` file shows the old mappings! How do I fix the module if I can't update the mappings?

  **A:** If you didn't update the `"version"` of the module, composer won't update any associated metadata in the lock file. To update the mappings and re-run the deploy process, try one of these things (ordered from least to most destructive):
```bash
# Option 1: Re-deploy all magento modules
$ composer run-script post-install-cmd -vvv -- --redeploy

# Option 2: Reinstall package
# Be sure to commit your changes first!
$ composer remove vendor/package
$ rm composer.lock
$ git checkout -- composer.json
$ composer install

# Option 3: Nuke and pave
$ rm -rf vendor web composer.lock
$ composer update
```

[package-mappings]: https://github.com/Cotya/magento-composer-installer/blob/3.0/doc/Mapping.md
[module-workflow]: https://github.com/delegator/magerock/wiki/Installing-Magento-Modules
