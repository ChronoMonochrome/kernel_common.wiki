Some changes in ours LK3.1 tree introduced  "deadsleep" issue - the phone doesn't wake up when is in deepsleep.

As it turned out, 3.0.31(XXLQL) doesn't have this bugs. Unfortunately changes between 3.0.31 and LK3.1 are too big to try use git bisect to fix it. 
For now I thinking about following fixing strategy:

1) try to boot LK3.0 from android sources and check whether bug exists or not {done, all bugs presents} -> 1.2

1.1) if not, then that means LK3.1 changes caused it and we can do almost nothing to fix it since changes between lk3.0 and lk3.1 are too big. Maybe more higher kernel versions won't suffers from this bug.

1.2) apply 3.0.1-3.0.31 incremental patches to LK3.0, to turn out whether here is fix or not.

1.2.1) if applying incremental patches solved the problem, there's only way to find which change is fix.

2) if bugs still not fixed, here's remained hard part of work - we should check and merge changes between LK3.0.31 and XXLQL. 
Theoretically these branches should be same - but probably they won't, and only god knows what are these changes...


EDIT.
**What's blowed up(more coming):**

error: could not apply 8dc9c79... PM / Runtime: Automatically retry failed autosuspends {lk3.0.10}


EDIT2. Remained changes from 2) didn't helped - then probably some changes since lk3.1-rc1 causes bug. It also turned out that bug presents in tree from  https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commits/951cc93a7493a81a47e20231441bc6cf17c98a37 - though this also might be related to merge conflicts, which occurs during merging 3_0_31 onto this.

What we have ATM - bug doesn't present in L3.0.0, but appears in https://github.com/ChronoMonochrome/android_kernel_ste-3.4/commits/951cc93a7493a81a47e20231441bc6cf17c98a3 , which  is from double bisect(tree from first bisect also has bug).