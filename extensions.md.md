## Extensions

### Basic standards
* Extensions should be written following the Magento Coding Standards.
* Extensions should never implement core hacks (as in modifying original Magento files).
* Extensions reusable for multiple customers should be in `app/code/community`. Extensions specific to a customer should be in `app/code/local`.

### Professional standards
* Extensions should always prefer event observers above XML rewrites.
* Extensions should always prefer XML rewrites above core copies.
* Extensions should never implement core copies (as in copying original Magento files to `app/code/community` or `app/code/local`) unless there is a really good reason for this.
* Extensions should not add theming data to `default/default` but `base/default` instead.

### Guru standards
* Extension code should be checked automatically when releasing a new version.
* Extensions should be made ready installable using `modman` and/or `composer`.
* Extensions should be shipped with unit tests.
* Extensions should have their non-Magento business logic separated from their Magento logic.