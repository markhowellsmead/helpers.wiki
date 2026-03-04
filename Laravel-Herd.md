## WordPress

### Multisite

Add the following driver to enable multisite in subfolder mode.

* https://github.com/fanaticdesign/wordpress-multisite-subdirectory-valet-driver

## Errors

### /usr/bin/env: mysql: No such file or directory

Make sure that the following line (or equivalent) is in your _.bash_profile_ or _.zprofile_.

    export PATH="/Users/Shared/Herd/services/mysql/8.0.36/bin:$PATH"