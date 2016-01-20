# dRonin releases

## Release-20160120 ("renatus")

### Vital statistics

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160120
* githash: 2831e945be9d4652992cebd6a0751d9bdc4e90bc / Release-20160120-0-g2831e94
* Jenkins build: http://jar.lyle.org:8080/job/dronin/94/
* Issues: https://github.com/d-ronin/dRonin/issues?utf8=✓&q=milestone%3ARenatus+

### Postmortem facts and opinions

* The release operated without a formal schedule because we were unaware of scoping of branding changes and new targets.  We have a better baseline to work from for future releases.
* The event system changes skewed with at-the-time out-of-tree targets-- Lux, BrainFPV, Naze32Pro, etc.  Because there were per-target changes, multiple downstreams missed the associated changes.  Some thought should be given in the future about how to "forcibly break" downstream trees in a way that is obvious.
* There were a few PRs that took multiple passes to get right and could have done with more thorough dev-testing and third-party-feedback.  Input wizard and switch arming were the main ones, and I (@mlyle) was guilty.
* A change was merged during the holiday period to alter default output rates that could have been harmful to physical servos (400Hz) and there was no community consensus behind.
* Various issues lingered "in people's heads" to the end of the cycle.  When we merge "incomplete" functionality there needs to be a blocking issue opened.  This included the lack of user notification of usage tracking and the final items for crash reporting.