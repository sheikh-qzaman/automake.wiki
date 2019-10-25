* autoreconf will generate configure and autom4te.cache from configure.ac file.
* Executing configure will generate another file config.status, whose job it is to generate files from templates.
configure script has two primary tasks:
* * Perform requested checks
* * Generate and then call config.status
* The results of the checks performed by configure are written into config.status in a manner that allows them to be used as replacement text for Autoconf substitution variables in template files (Makefile.in, config.h.in, and so on).
* autoscan scans the configure.ac file and finds problems in it and generates configure.scan file as a suggestion.
* Autoconf is all about portability and, unfortunately, the Unix install utility is not as portable as it could be. From one platform to another, critical bits of installation functionality are just different enough to cause problems, so the Autotools provide a shell script called install-sh (deprecated name: install.sh). This script acts as a wrapper around the system’s own install utility, masking important differences between various versions of install.
* autoheader will generate a properly formatted header file template for you based on the contents of configure.ac, so you don’t often need to write config.h.in templates.