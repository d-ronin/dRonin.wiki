# dRonin releases

## Release-201805xx ("Inconceivable")

### Changelog (draft)
- Core controls and functionality improvements:
  - __LQG (Linear Quadratic Gaussian) control added as an alternative to PID__.  To use, autotune and then configure LQG or LQGLeveling flight modes.
  - Increased maximum yaw axis PID limits, as some real crafts with small propellers were hitting them.
  - Introduced ability to limit the maximum speed commanded from individual motors (i.e. artificially limit kV to run 4S motors on 6S)
  - Ability added to specify thrust mode separately for each stabilization bank
  - Improvements made to control input smoothing/interpolation
  - Autotune now calculates hangtime and vertical / altitude hold control constants
  - __Flipover mode__
    - Drives motors on one "edge" to flip the vehicle back upright
    - "To configure, configure a quad with 3D output thrust, and flight mode FlipReversed.  In this flight mode, hold the stick left, right, forward, or back (or other directions, I guess ;) and apply a small pulse of throttle to roll upright."
- __Major rearchitecture of radio telemetry__
  - RFM22b "protocol" removed, OpenLRS protocol is now always used
  - Substantial improvement to telemetry throughput
  - Simultaneous telemetry and control is reliable
  - Inter-operable with OpenLRSNG
  - Easier binding from within GCS (new Radio tab on config widget), TauLink gadget and RFM bind wizard removed
- Target and hardware support:
  - Revolution: support a wider variety of "OmnibusF4" clones, including barometer support.
  - POSIX simulator renamed from `sim` to `flightd`
  - Support for various sensors and receiver protocols added to flightd
- Usability improvements:
  - Default battery voltage ADC ratio changed from 15.7:1 (Attopilot etc.), to 11:1 (MultiWii/Naze32 and later derivatives)
  - FrSky telemetry now uses detected battery cell count
  - Manual buzzer now triggers actuator (motor) beeping as well
  - GCS warns when collective channel is configured on anything other than collective pitch helicopters
- Code organization and cleanup of deprecated items:
  - Removed FrSky PWM RSSI
  - Python API moved to Python 3 (Python 2 support is not a goal anymore)
  - Substantial improvements to Python API
  - API is now used to run flight scenarios on the simulator (flightd) in CI unit tests
  - Telemetry (UAVTalk) protocol handling improvements on both ground and flight side, including greater consistency with LibrePilot protocol changes.

- Numerous cleanups and bug fixes
- Numerous build system and automated testing improvements

## Release-20180212 ("Wired")

### Vital statistics

wired faulty release (pulled):
* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20180212
* Githash: b12f6e9a0ace09380a75851a70078773b0c9671c / Release-20180212
* Jenkins build: http://jar.lyle.org:8080/job/dronin/1623/
* Issues: https://github.com/d-ronin/dRonin/milestone/7?closed=1

wired main release:
* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20180212.2
* Githash: 020e58fb5cda5c1dedf5ee81712de18fc81ecd32 / Release-20180212.2
* Jenkins build: http://jar.lyle.org:8080/job/dronin/1629/

### Postmortem facts and opinions

* Screwed up androidGCS despite checklist improvement.
* Mac OS X artifacts were invalid (?)
* Showstopper bug with arming resulted from last-minute corner arming change.
* I think the bug with the arming was highly avoidable--- it was ill-advised to make and pressure-through a risky change at the last minute, and if it was going to happen there should have been more validation of adjacent functionality.  The Mac OS X one happening on the release artifacts was less-so, as the intermittent issue wasn't known.  Still, artifacts should always get verified.
    - Perhaps stderr should be filtered to different file so changes in (error) build output are more noticeable? And ideally fix as much stderr spam as we can to further help this. Might have a chance of warning us about these kinds of things earlier, cause still unknown at this point though so may not have helped at all.
* Not having shipped in a long time (rusty), and being desperate to ship because of other commitments, results in badness.
* USB bug still lingers.
* The cycle dragged in the middle because core developers had lots of other things to do.  Eventually kicked this one out the door so high-risk, high-value work could proceed.

## Release-20170717 ("Neat")

### Vital statistics

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20170717
* Githash: 1283f27266354d876bb4d8b3a8c430d880ad49ca / Release-20170717
* Jenkins build: http://jar.lyle.org:8080/job/dronin/1323/
* Issues: https://github.com/d-ronin/dRonin/milestone/6?closed=1

### Postmortem facts and opinions

* As always, putting off complicated work results in feature creep, churn, and release date uncertainty.
* USB bug still lingers.
* RE1 continues to be difficult to support.
* AndroidGCS is annoying to release, tried to improve with checklist change for next time.

## Release-20170213 ("Artifice")

### Vital statistics
artifice main release:
* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20170213
* Githash: c2c09f38dae6b8e36a1d99a16356ad500a6a97b8 / Release-20170213
* Jenkins build: http://jar.lyle.org:8080/job/dronin/891/
* Issues: https://github.com/d-ronin/dRonin/milestone/5?closed=1

artifice 20170213.1 hotfix:
* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20170213.1
* Githash: 190852f30b66c31db269eb9b1ff83c3702ac16f3 / Release-20170213.1
* Jenkins build: http://jar.lyle.org:8080/job/dronin/940/

### Postmortem facts and opinions

* Chose to run a risk of regression by merging new Qt late; it's likely GCS is more crashy as a result.
* Work continued to trickle in very late in process until merge button was forced to be pushed by hardware timelines.
* It's a real pity the USB bug was not fixed before release, even if it is an old issue.
* RE1 significantly regressed with a LED bug that was not detected in the 2 months before release.

## Release-20161004 ("Quixote")

### Vital statistics
quixote main release:

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20161004
* Githash: dd27a7f8f4c5b66265b76f67d40a8f0e115038f7 / Release-20161004
* Jenkins build: http://jar.lyle.org:8080/job/dronin/671/
* Issues: https://github.com/d-ronin/dRonin/milestone/4?closed=1

### Postmortem facts and opinions

* Seemed like we tried to run this cycle too aggressively.  Chose to slip a couple weeks in the middle and it was still super fast.
* Likewise I think we all got burnt out towards the end.
* However, the actual PR queue and fixing activity at the end was really rather tame.
* Took time to redocument aspects of release process.
* Release process was not followed for 20161004.1 and as a result build was not locked or updated here.

## Release-20160720 ("samsara")

### Vital statistics

samsara hotfix 1:

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160720.1
* Githash: 74b7422cb1e0fd7c7bab3a7319f2f900de07ba8c / Release-20160720.1
* Jenkins build: http://jar.lyle.org:8080/job/dronin/468/

samsara main release:

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160720
* Githash: d6550c854fb43a052581b7fa9eb3088797cb7302 / Release-20160720
* Jenkins build: http://ci.dronin.org:8080/job/dronin/464/
* Issues: https://github.com/d-ronin/dRonin/issues?utf8=✓&q=milestone%3ASamsara%20

### Postmortem facts and opinions

* Made an unnecessary hotfix, not awesome.
* As always, big churn at the end and panic.
* Shipped with regressions to CC3D + PPM.

## Release-20160409 ("tanto")

### Vital statistics

tanto hotfix 2: 

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160409.2
* Githash: b04a62e25c3e60ce1ed5a62c856367376b387a6a / Release-20160409.2
* Jenkins build: http://ci.dronin.org:8080/job/dronin/319/

tanto hotfix 1:

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160409.1
* Githash: 5ad1de119ee230bae39e095478e69fccce3e142d / Release-20160409.1
* Jenkins build: http://ci.dronin.org:8080/job/dronin/303/

tanto main release:

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160409
* Githash: 7c456112392f96205ec12b74e9f00ffb4a6947f7 / Release-20160409-0-g7c45611
* Jenkins build: http://jar.lyle.org:8080/job/dronin/293/
* Issues: https://github.com/d-ronin/dRonin/issues?utf8=✓&q=milestone%3Atanto+

### Postmortem facts and opinions

* A lot of risk was incurred late in the cycle by decisions to add NazeR6 support and the upgrader features.  There was a lot of churn and the normal test cycle was disrupted.
* The Lux target was problematic.  There are insufficient users on it and regressions affected it a number of times and were undetected.
* There was confusion with makefiles and thrash.
* Two hotfixes were needed.  The first one was minor, and added support for inverted SBus and corrected a long-standing problem with bootloader detection on Windows.  Unfortunately, the first hotfix regressed PPM on Naze32, and required a second hotfix.

## Release-20160120 ("renatus")

### Vital statistics

Renatus hotfix 1 (numbered 3 because there were two "bad" set of artifacts first):

* Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160120.3
* githash: 26641eef4a24ff58a8d93d76088f0d1c7085ee4e / Release-20160120.3-0-g26641ee
* Jenkins build: http://jar.lyle.org:8080/job/dronin/108/

Renatus main release:

* ~~Release page: https://github.com/d-ronin/dRonin/releases/tag/Release-20160120~~
* githash: 2831e945be9d4652992cebd6a0751d9bdc4e90bc / Release-20160120-0-g2831e94
* Jenkins build: http://jar.lyle.org:8080/job/dronin/94/
* Issues: https://github.com/d-ronin/dRonin/issues?utf8=✓&q=milestone%3ARenatus+

### Postmortem facts and opinions

* The release operated without a formal schedule because we were unaware of scoping of branding changes and new targets.  We have a better baseline to work from for future releases.
* The event system changes skewed with at-the-time out-of-tree targets-- Lux, BrainFPV, Naze32Pro, etc.  Because there were per-target changes, multiple downstreams missed the associated changes.  Some thought should be given in the future about how to "forcibly break" downstream trees in a way that is obvious.
* There were a few PRs that took multiple passes to get right and could have done with more thorough dev-testing and third-party-feedback.  Input wizard and switch arming were the main ones, and I (@mlyle) was guilty.
* A change was merged during the holiday period to alter default output rates that could have been harmful to physical servos (400Hz) and there was no community consensus behind.
* Various issues lingered "in people's heads" to the end of the cycle.  When we merge "incomplete" functionality there needs to be a blocking issue opened.  This included the lack of user notification of usage tracking and the final items for crash reporting.
* A hotfix was necessary because minor issues were missed during the cycle.
  * Throttle reversal did not work in input wizard and was tricky to set up otherwise because of a range validation bug.
  * BrainFPV alarms had been broken for a month and no one noticed :/
  * The .deb package was missing firmware
  * Lumenier LUX UART configuration was incorrect.