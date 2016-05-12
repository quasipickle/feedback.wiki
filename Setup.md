##Including in your project##
Feedback can be included 2 ways - either by directly `require()`ing the class file, or auto-loading it.  Feedback is not available as a package in anything (Composer, etc).

### require() ###
Since pretty every page in your project could be capable of generating errors, it could make sense to simply `require()` the class file in your `index.php` or `bootstrap.php` file.

### auto-load ###
How you auto-load determines how you would incorporate Feedback into your auto-load procedure.  One common approach is to map namespaces to directories in your project.  For this purpose, Feedback lives in the "\Component" namespace.