# Building

## Recipe for target 'token.c' failed

If you are getting the following error during build:

> ```
> $ make
> ...
> test -f token.c || /bin/bash ../../config/ylwrap token.l .c token.c -- :
> Makefile:728: recipe for target 'token.c' failed
> make[2]: *** [token.c] Error 1
> make[2]: Leaving directory '/vagrant/openbsm/bin/auditdistd'
> Makefile:359: recipe for target 'all-recursive' failed
> make[1]: *** [all-recursive] Error 1
> make[1]: Leaving directory '/vagrant/openbsm/bin'
> Makefile:415: recipe for target 'all-recursive' failed
> make: *** [all-recursive] Error 1
> ```

... you are probably missing `bison`.
