Some changes in LK3.1 tree introduced so called deadsleep bug - the phone doesn't wakeup when is in deepsleep.
As it turned out, 3.0.31(XXLQL) doesn't have this bug. Unfortunalely changes between 3.0.31 and LK3.1 are too big to try use git bisect to fix it. 
For now I thinking about following fixing strategy:

1) try to boot LK3.0 from android sources and check whether bug exists or not

1.1) if not, then that means LK3.1 changes caused it and we can do almost nothing to fix it since changes between lk3.0 and lk3.1 are too big. Maybe more higher kernel versions won't suffers from this bug.

1.2) apply 3.0.1-3.0.31 incremental patches to LK3.0, to turn out whether here is fix or not.

1.2.1) if applying incremental patches solves the problem, there's only way to find which change is fix.

2) if bug occurs in lk3.0.31 then we should check whether [bootloop fix](http://github.com/ChronoMonochrome/kernel_common/wiki/LK3.x--bootloop-fix) caused it or not - we have to use arch/arm/* files from XXLQL 3.0.31 tree instead.

3) if bug still not fixed, here's remained hard part of work - we should check and merge changes between LK3.0.31 and XXLQL.