# History of Changes

## 2026.11.1 - unreleased

Sheep

- improve performance of Hdf5-Writer by adding shuffle and optimizing chunking of timeseries
- fix shared-mem access (potential bug)
- add & update performance-benchmarks
- fix writing gpio-mask to PRU
- fix emu with no power-tracing
- new experiment parameters for emulation
  - add rescale factor for eenvs
  - add start_offset for eenvs
- improve performance substantially (emu & hrv)
  - use float-point-ops for power-calculation
  - avoid cache-problems in hdf5-datasets (power-trace @ full rate)
  - gpio sampling costs much less overhead
  - pre-shape predictable datasets (less file-IO)
  - use latest libver for h5py to improve chunking-performance
  - grow datasets by 10x chunk-size by default (100x for GPIO)
  - files compress better
  - replace np.shape[0] by len(np) (its faster)
  - membuffers pre-assemble views that are handed out to the queues
  - rate-limit monitors and recorders
  - switch from multiprocessing.queue to queue.queue for less overhead (also for logging)
  - prevent h5-group-lookups during runtime and don't compress message-datasets
  - uart-logging with adaptive data-size at fixed 20 Hz collection-rate
  - avoid querying length from hdf5-datasets
  - make progress-bar less demanding (0.5 Hz instead of 10?, also less compute)
  - make mem-buffers more efficient, less copies, more views (5-10 %points less cpu-util)
  - improve performance of sysfs-access-fns used in main loop (14x faster)
  - kMod - reduce update rate for pru-messages from 2kHz to 500 Hz
- main loops for emu & hrv are less blocking
  - put recorders (IV, power and PRU-Util) into threads, fed by queues
  - only input-data for emu is buffered once and can block the loop
  - every recorder is now able to drop data (if queue full)
- monitors got substantial upgrades
  - add .check_status() to determine health of embedded data
  - add .flush_queues() to make sure data is fully written
  - add .shutdown_thread() to minimize boilerplate-code
  - add parameters (ignore unrelated errors, customize allowed sync-offset)
- derive info about supported samplerates from core-lib
- reduce chunk-size of power-tracers (to hopefully reduce the large writeburst)
- teach pytest to respect small tmpfs-partition (cleanup between tests)
- improve error-logging
  - dmesg, PTP, ntp, PHC2SYS now record the priority-level and relay everything above warning-level to sheep
  - double monitors for each PHC2SYS & PTP were fused in one
  - monitors for PHC2SYS & PTP warn about too high sync-offset or sync-compensation (now 50 us / 5 MHz, was 500 us, 50 MHz)
  - backlog is limited to 10 entries; was 60 and resulted in stale errors getting re-mentioned
- rate-limit the initial buffer fill to avoid network-congestion on testbed
- optimize usage of subprocesses (avoid shell, request text, ...)

Watchdog

- add tooling to automatically update the hostname. This is helpful when swapping SD-Cards of the observers as this was the last manual update step. The hostname is derived from the MAC address. This will only work if the MAC address is found in the observer-fixtures of the testbed-client.
- make system immune to faulty config (avoids exception-loop with high cpu-util)

Herd

- add forced reboot via sysrq (CLI `unstick`). SYSRQD_KEY must be present in env-variables
- make .open() less demanding
- relax most timeouts and catch more errors during remote-cmd
- add debug-output when checking content

Ansible

- cleaning-role
  - keep shepherd/.git dir
  - remove more packages
  - speed up package-removal
- harden_fs - remove new swap, improve root-detection
- maintenance-role - integrate harden_fs
- observer-role
  - allow adding datastorage without connection
  - grow root-partition/FS (disabled for now)
- general speedup by using new config-options (fact caching, skipping compression, keeping ssh-connections)
- improve sshd-stability
- ptp-host-role
  - revert to use included PTP
  - try normal hw-filtering
  - disable PTP-compiling and reload systemd after setup
- image-acquire-script is faster and reports errors
- add playbook for updating kernel (for testbed usage)
- remove free-running strategy (slower but better to follow)

Kernel-Update 6.1 - Main Improvements:

- switch from 4.19.94-ti-r74 (2018-10) to 6.1.83-ti-r39 (2022-12)
- simplify device-tree (downward compatible)
- makefile for device-tree compiles & installs all possible variations
- generalize GPIO-usage via sysfs (downward compatible) as gpiochip# is initialized async and order can change on newer kernel versions
  - gpio-access via sysfs is now ready for kernel 6.1 to 6.18 (tested)
- migrate to newer kernel API
- heavily improve safety of kMods init-phase & shutdown
- migrate to newer pru support package (5.9 to 6.5) with different style of reserving interrupts
- resolve issue with OCMC-RAM that is used by shepherd-cache and power-management
- OCMC - disable zeroing discarded blocks
- OCMC - fix out of bound access bug
- SYNC - small improvements
- Sync - give more info about current sync-state
- OCMC - is now paused, restarted & reset when PRU-firmware is changed

Kernel-Update 6.1 - Downsides:

- OCMC-Cache between System and PRU is only half from before (it's partly used by linux)
  - from 64 kByte or 82 ms buffer to 32 kByte or 41 ms
  - power management (PM) uses the first 8 kByte, but cache-design needs 2^n
  - PM could be turned off (runtime-command available), but no one guarantees, that the OCMC isn't written to -> one could try to modify the device tree and NOT reserve that 4+4 kByte and check if system sticks to it (using shepherd resulted in a kernel panic when that shared area was modified)

Kernel-Update 6.18:

- migrate from 6.1.83-ti-r39 (2022-12) to 6.18.53-bone55 (2025-11)
- that's the first kernel-version that fully supports the beaglebone green eco
- device-tree - build-process now uses provided includes (less custom, error-prone code)
- read/write-performance seems to have improved ~ 10 %
- add back benchmark for ktimers

PRUs

- fix rare single timejumps to 100ms in the past in gpio-recording
- fix compilation of firmware for GCC
- disable check for working ADC

Misc

- add stress-test for the testbed (heavy datarates for the oberservers)
- add custom compiled PTP
- add traffic-control-service to improve ptp (ptp with e2e-sync assumes a symmetrical channel)
- update cape-errata, h5-benchmark
- sheep - fix exception during end of resync
- make sys-fn more friendly to external testbench
- add rumdl to lint markdown files
- update deps

Speed-Benchmark on a Beaglebone Green (compiled from [testbench_direct_rw](https://github.com/nes-lab/shepherd/blob/main/software/python-package/tests_manual/testbench_direct_rw_results.md)):

| type          | static (60s R/W) | random (60s R/W) |
|---------------|------------------|------------------|
| none-base     | 2.970 / 11.593 s | 2.988 / 10.646 s |
| lzf-base      | 4.024 / 17.988 s | 3.588 / 26.893 s |
| gzip1-base    | 5.960 / 21.154 s | 6.777 / 29.791 s |
| none-shuffle  | 3.882 / 12.330 s | 3.886 / 11.226 s |
| lzf-shuffle   | 3.994 / 10.913 s | 4.231 / 20.715 s |
| gzip1-shuffle | 4.901 / 12.583 s | 5.932 / 22.650 s |
| gzip6-shuffle | 4.947 / 14.875 s | 5.847 / 24.561 s |

Selected general improvements (compiled from [benchmark_modes](https://github.com/nes-lab/shepherd/blob/main/software/python-package/tests_manual/benchmark_modes_results.md))

On testbed / old software-versions

| type                          | cpu_min | cpu_max | cpu_mean | MiB/s | note                   |
|-------------------------------|---------|---------|----------|-------|------------------------|
| EMU optimized ivtrace         | 54      | 100     | 72.5     | 1.087 | had errors, incomplete |
| EMU optimized notrace         | 31      | 100     | 44.5     | 0.002 |                        |
| EMU power & samplerate=10     | 47      | 100     | 63.8     | 0.003 |                        |
| EMU power & samplerate=1000   | 57      | 100     | 69.5     | 0.010 |                        |
| EMU power & samplerate=100000 | 68      | 100     | 82.8     | 0.501 |                        |
| EMU iv & samplerate=10        | 42      | 88      | 56.7     | 0.003 |                        |
| EMU iv & samplerate=1000      | 44      | 100     | 58.6     | 0.010 |                        |
| EMU iv & samplerate=100000    | 66      | 100     | 79.1     | 0.687 |                        |
| EMU uart datarate57600         | 63      | 100     | 82.5     | 0.685 |                        |

New Version

| type                          | cpu_min | cpu_max | cpu_mean | MiB/s | note      |
|-------------------------------|---------|---------|----------|-------|-----------|
| EMU optimized ShpInput ivtrace  | 30          | 73          | 45.0         | 0.475        |            |
| EMU optimized ShpInput notrace  | 11          | 36          | 18.3         | 0.001        |            |
| EMU optimized hrvformat ivtrace | 23          | 80          | 42.4         | 0.475        |            |
| EMU optimized hrvformat notrace | 12          | 36          | 17.0         | 0.001        |            |
| EMU power @ samplerate=10       | 20          | 41          | 30.5         | 0.001        |            |
| EMU power @ samplerate=100      | 21          | 40          | 31.2         | 0.002        |            |
| EMU power @ samplerate=1000     | 19          | 45          | 30.3         | 0.005        |            |
| EMU power @ samplerate=10000    | 22          | 44          | 31.9         | 0.041        |            |
| EMU power @ samplerate=100000   | 26          | 92          | 43.3         | 0.370        |            |
| EMU iv @ samplerate=10          | 18          | 34          | 27.9         | 0.001        |            |
| EMU iv @ samplerate=100         | 17          | 46          | 28.7         | 0.002        |            |
| EMU iv @ samplerate=1000        | 14          | 42          | 28.9         | 0.006        |            |
| EMU iv @ samplerate=10000       | 11          | 45          | 31.1         | 0.050        |            |
| EMU iv @ samplerate=100000      | 31          | 72          | 43.9         | 0.476        |            |
| EMU gpio datarate57600        | 34      | 77      | 48.3     | 0.287 |           |
| EMU gpio datarate115200       | 42      | 86      | 53.3     | 0.372 |           |
| EMU gpio datarate230400       | 51      | 92      | 62.3     | 0.519 |           |
| EMU gpio datarate460800       | 66      | 97      | 76.1     | 0.768 |           |
| EMU gpio datarate921600       | 86      | 100     | 96.9     | 1.128 | high load |
| EMU gpio datarate1000000      | 62      | 100     | 99.3     | 1.223 | high load |
| EMU gpio datarate=57600         | 22          | 87          | 38.0         | 0.309        |            |
| EMU gpio datarate=115200        | 29          | 87          | 41.8         | 0.392        |            |
| EMU gpio datarate=230400        | 30          | 100         | 50.4         | 0.546        |            |
| EMU gpio datarate=460800        | 33          | 100         | 63.0         | 0.787        |            |
| EMU gpio datarate=921600        | 18          | 100         | 81.8         | 1.146        |            |
| EMU gpio datarate=1000000       | 10          | 100         | 85.2         | 1.238        |            |
| EMU uart datarate=57600         | 41          | 71          | 57.0         | 0.231        |            |
| EMU uart datarate=115200        | 31          | 80          | 59.5         | 0.240        |            |
| EMU uart datarate=230400        | 42          | 87          | 62.8         | 0.252        |            |
| EMU uart datarate=460800        | 60          | 88          | 69.0         | 0.270        |            |

## 2026.07.1

Sheep

- emu - exit measurement loop when PRU switches to idle
- emu & hrv - exit non-zero if an error (or worse) was handed to logger during measurements
- emu & hrv - force small 1 or 10 ms breaks in main loop (depending of workload)
- emu - fix high CPU load during last 10 s of measurement (small chunks were activated too early)
- emu - properly exit main-loop when faulty condition is detected
- monitors - add backlog as argument
- monitors - add raw logs for ptp & phc2sys
- monitors - give more time to quit and just warn if that fails
- remove host-name and process-id from monitors
- gpio-recorder - decrease chunk-size from 1 MiB to 500 kiB (even out cpu-load)
- resync CLI-option now waits for PTP to settle (with custom timeout)
  - herd now uses that exact function from sheep
- mount CLI-option now reconnects and checks availability of network drives

Programmer - SBW / msp430

- add forced mode, that ignores errors during device.open()
- inform via CLI, that data-rate option is ignored (SBW has fixed speeds)

PTP - tune to be less susceptible to high CPU load

- increase prios and change scheduler of ptp-kworker, ptp, phc2sys
- increase timeout for answer of kworker (PTP tends to jump)
- increase prios of socket and dscp type (QoS)
- set clients to "clientOnly 1" (this needs a dedicated timeserver)
- prioritize clock of server setting priority1, clockAccuracy, ClockClass to make it a (fake) GM
- sync GM of server via NTP / chrony
- ~~bump prios of all kworkers and network-service~~
- ~~activate filter for hw-timestamping~~

Misc

- herd - log-fetching differentiates active from failed instances (exit-code -1)
- all CLI-tools exit non-zero when receiving external signal
- herd - resync-cmd uses implementation of sheep
- herd - added mount-cmd, uses implementation of sheep

## 2026.06.2

Make the root filesystem less prone to errors

- added playbook `dev_harden_rootfs.yml`
- strategy 1 - move temporary data from FS to RAM
- strategy 2 - make mounting of root-filesystem more robust
- strategy 3 - check filesystem on every boot
  - this caused the kMod to NOT start up, because PRU0 could not load firmware, because allocation of buffers in DRAM failed
  - 3 possible fixes were tried (<https://github.com/nes-lab/shepherd/issues/162>), all failed
  - ~~migration to a newer kernel is recommended~~
  - **increasing Contiguous Memory allocation (CMA) in u-boot from 50M (default) to 200M solved the issue**

Programmer

- OpenOCD now works with v2 capes and is able to program, mass-erase and chip-erase the nRF52 (and probably all other supported targets)
  - this will replace the limited pru-programmer

KMod - fix sporadically failing start of module

- increasing CMA (see above) fixed the issue of a sometimes failing load of the module due to a failed allocation
- PRU0-firmware requests ~47M of RAM, which was dodgy for a 50M default value
- benchmarks show no degradation over 400 loads. mean-time = min time = 390 ms (before it needed ~40 s sporadically)
- available cma can be checked with `cat /proc/meminfo | grep Cma`

Other Changes

- kModule informs about buffer-specs in DRAM (address & size)
  - also tests size of buffers it can see
- ansible: add internet-watchdog to observer-role -> in addition to dedicated watchdog IC, which restarts system when reset-pin is not constantly polled, this internet-watchdog checks access to remote IP addresses and restarts system if the network is down

## 2026.06.1

PRU-Programmer got the same reliability-booster as emulation & harvester

- PRU logs that settings were applied
- python checks if config was written correctly to PRU-memory
- python checks if PRU applied settings
- note that the programmer got more reliable with the last release as well -> forced pru-resets are not occasionally discarded

Sheep

- cleaner exit on already misbehaving sheep-routines
- ID-patching now informs if it skips due to wrong file-format
- shorten programmer error-count before failing -> gives more time for retries

KMod - fixed leakage of Pru-handles during loading and unloading of module

- when PRUs were not fully ready during boot, references were lost in several places
- during removal, the references were not returned at all
- code was made much safer by handling all possible code-paths (proper cleanup)
- test with `sudo lsmod | grep pru_rproc` before and after `sudo python3 python-package/tests_manual/testbench_kernelmodule.py`
  - reference count of sub-modules is correct and does not increase during usage

## 2026.05.1

Sheep

- improve handling of kernel module - this prevents an endless reload-loop
- prevent early exit if power-tracing is disabled (10 s missing)
- ~~transform pru_util into a monitor-thread to prevent overfilling buffer during waiting~~
  - bad idea as a non-atomic monitor-thread corrupts shared-memory-access
  - better: add pre-experiment-loop that collects pru-util data
- add pre-experiment loop that collects pru-util data (avoids warning to user)
- sheep - read back and verify written settings in pru-memory (now default for emu & hrv)
- verify that settings where actually applied in PRU before starting a measurement (wasn't fully done for hrv)
- virtual harvester - ivsurface recorder - add fixed-length and automatic cutout-mode
  - the config-model got new parameters and the firmware is respecting them
  - documentation can be found here: <https://github.com/nes-lab/shepherd/blob/main/docs/user/virtual_harvester.md#ivsurface---transition-cutout>

KModule

- allow reading and resetting pru-applied-settings-flag
- bugfix - forced PRU-reset could be discarded before

Watchdog

- add network-checker that pings 5 internet-hosts and reboots after all failed
  - feature is turned off per default as it can misbehave in harvesting-scenarios without internet access
- config is located @ `/etc/shepherd/watchdog.yaml`

Ansible

- install / build rYAML separately from install sheep

Github

- compile PRU-firmware with GCC 16.1, gnupru 2026.05

## 2026.04.2

This update brings performance improvements, fewer bugs and removes limitations that are problematic for additional future testbeds.

**Breaking Changes:** The whole shepherd-software-stack will have to be updated.

### Highlights

- execution time of VSrc on PRU significantly reduced by > 20%
- increased resolution and range of LUT-division for VSrc in PRU
- use more safe math FNs in vsource code (now, that there is room)
- fix wrong cal being used when tracing energy storage
- add support for new cape hardware v2.5e (more target IO, two power good pins)
  - the altered wiring frees up PRU1 - so idle GPIO sampling improves by 20 % (from 1.4 to 1.67 MHz)
- power-good is now calculated with two pins in mind (low & high threshold) and automatically falls back to hysteresis if second pin is missing in hardware (capes before v2.5)
- massive speedup of sheep-tool, see <https://github.com/nes-lab/shepherd/issues/150> for benchmarks
  - big refactoring or core-lib and cli.py to avoid expensive imports
  - replace PyYAML with faster ryaml

### Details

Sheep

- fix for a fix #133 - tracing intermediate voltage now works as expected
- move from setuptools to uv
- unittests - limit tests to capabilities of cape (hrv, emu)
- CLI - add `resync`
- ~~increase warning for pru0-util from 95 % to 98 %~~ (reverted for early warning of overload)

PRU

- fix wrong cal being written to PRU when tracing energy storage
- optimize LUT-division to cover 0.13 to 16 V and be more precise and less compute-heavy
  - add python script for calculation and visualization
- add special mul32e() to allow full expansion u32*u32 = u64
- optimize VSrc in PRU0 to use less u64-calculations
  - utilization drops from 96 % mean, 99 % max with a heavy config to 75 % / 78 %
  - fixes #123
- use more safe math FNs in vsource code
- internal refactoring & renaming mostly around BATOK (now called power good)
- activate `-Wpedantic` for py-module / c-code and fix warnings
- activate `-Wpedantic` for pru-firmwares / c-code ~~and fix warnings~~
- PRU0 - add error when gpio-trace result won't fit into current buffer-design

Support for new cape hw v25

- split & add device-tree to support both capes
- add cape-abstraction to PRU, sheep, ansible
- test both cape versions in GH workflows
- add `CAPE_HW_VER` to build-systems for altering config
  - `shepherd-sheep eeprom read --hw-version` now returns that version (i.e. prints `25` on screen)
- power good is now calculated with two pins in mind (low & high threshold)
  - it is automatically translated to hysteresis if second pin is missing
  - for cape v2.5 it will be set on PRU0, making room for slightly higher GPIO-tracing rates
- PRU0 - disable LED-DEBUGGING as all available pins are used for IO on cape 2.5 (will also make GPIO-Tracing faster)
- the new cape has a different wiring - the PRU1 sampling GPIO has less maintenance to do
  - so the worst execution time resulted in 1.4 MHz idle sampling before
  - the new cape is able to sample at 1.67 MHz (minimum, idle) -> 20 % improvement

Misc

- python-tools
  - modernize codebase
  - switch from utf-8-sig to plain utf-8
- py / uv - abandon global cache
- ansible
  - improve uv commands
  - make scripts compatible with new cape
  - repair and tune functionality
  - extend cleanup before image-generation
  - add config for journald, to limit storage usage
  - tweak renaming of hostnames
- documentation
  - improve information about compatible linux distros
  - add info about how to set up a read-to-use linux-image
  - add info about how to switch software to another cape-versions
- internal - move doc for the release-procedure to root readme
- hardware
  - add case for observer
  - add test-routine for new capes
  - update testbed information-sticker
  - add cage for cape
  - add bulk holders for up to 5x cape and 10x target PCBs (can be configured via OpenSCAD)
  - add cable clip 3d-file
  - revert deprecation of cape v2.4c, as it is essential for harvesting
- herd - add timediff-command
- cal-tool
  - add plotting-script to show multiple cal
  - add CLI-command to plot a cal
- add zizmor to find vulnerabilities in GH actions
  - explicitly clear permissions of GH-actions and reduce elevation-surface
- **tested**: ansible install, pytest sheep, pytest herd windows, ~~pytest shepherd_pru~~ unchanged

## 2026.02.1

- project changes to stable and adjusts version-format to `YYYY.MM.r` (year, month, release-number)
- this release needs core-lib >= 2026.02.1 due to new features
- new virtual battery (generalized energy storage for vsource)
  - pru-firmware (c-code) got port of python-model
  - models and parametrization were evaluated in core-lib
  - added [documentation for storage](https://nes-lab.github.io/shepherd/user/virtual_storage.html)
  - update python pru-module (sim interface to c-code)
  - extend testing of custom math functions (c-code)
  - make storage configurable via kernel-module and sheep-package
  - added [performance analysis](https://github.com/nes-lab/shepherd/blob/main/software/debug_compare_vsources/README.md) that documents harvesting and emulation results (python models vs. c-code vs. emulation by pru-firmware)
- sheep
  - ~~won't exit with != 0 if config is not for that specific sheep~~
  - improve and bugfix resampling of output-data (also direct power-calculation) -> numpy brings beaglebone to a halt on vector-float-operations during measurement
  - add benchmark to find the cheapest resampling method
  - fix csv-header for pru-util
  - use ExitStack() more correctly
  - speed up & stabilize reload of kernel module
    - factor 8, later ~ x12, so from 8 to 45 s down to .7 s
    - this shaves 20 min off unittests and makes them run through again
  - disable changing fw of Pru1 (gets now automatically selected, based on fw for pru0)
  - improve warning of watchdog for possible fifo-overflows (more explaining, less scary)
  - use correct scaling for sampling intermediate power values (bugfix for #133)
  - bugfix for stopping prematurely while collecting remaining data
- herd
  - threads now have a configurable timeout for safer runtime (`.run_cmd()`, `.get_file()`, `.put_file()`)
  - cli-command `shell` now has an additional timeout-argument which defaults to 60 minutes
  - add `.min_space_left()` to determine observer fill-level (cli `storage`)
  - add `.service_is_active()`, `.service_is_failed()` to determine status
  - add `.service_get_logs()` & `.service_erase_logs()` to fetch terminal output
  - add separate `.reboot()` to already existing `.poweroff()`
  - add `.kill_sheep_process()` to get a clean slate
  - add `.open()` to re-add hosts that were offline before
  - `.check_status()` now directly monitors sheep-software (not only service)
  - put & copy of files now removes possible prior files at destination
  - progressbar is now more responsive, as it constantly cycles through all still active threads
  - add option to disable progress-bar via `.disable_progress_bar()` and `--no-progress`, to keep logs clean
  - add `.find_invalid_content()` to determine state of files external to DB
- PRU
  - improve over / underflow-protection of variables for harvester, storage, converter
  - allow disabling aux functionality (small overhead not needed for testbed) via `ENABLE_AUX` compile-switch
  - add more unittests for c-code via python-module
  - tests pru-code automatically via GitHub workflow
  - bugfix in statemachine of PRU0 - wait_for_state() sometimes locked up with "reset"
  - simplify debug-switches for PRU1
- kMod
  - fix race-condition bug that prevented start of pru0 (reliably-improvement)
  - disable experimental code - not compatible with non-ti kernel
  - verify canaries less often (~ 2 min)
  - reduce wait-time of kernel-module after pru-firmware is loaded (300 ms -> 10 ms) after analyzing the PRU-init behavior
  - optimize firmware-switching of PRUs (now simultaneous instead of sequential)
  - reboot both PRUs even if only one firmware was changed
  - selecting firmware for Pru0 now also writes accompanying fw for pru1
- py-packaging:
  - allow installing everything via `.[all]`
  - switch to UV (from pip)
  - improve query for version-numbers
- switch to uv for python tooling (on observer)
  - tools are installed via `uv tool install /opt/shepherd/software/python-package/.`
  - for testing there is a jane-venv automatically activated for jane and root (pytest has to be done from `sudo su`)
  - ansible, services and packages are migrated
- datastorage integration -> improve mounting parameters
- switch to uv for dev-environment
  - also for installing py-sheep on observers
  - also for GitHub workflows
- switch to prek as replacement for pre-commit
- ansible
  - remove usage of nelson boot scripts (update kernel & grow partition)
  - try newer non-ti kernel
  - make cleaning-role safer
  - improve kernel preparation
  - switch python components to UV ~~and venv~~
  - improve usage via UV, without venv
  - improve modifications to user-account (custom sudoers-file and generalized .bashrc)
- improve usage of ntpdate for forced resync
- update tooling
- **tested**: pytest sheep, pytest herd windows, pytest shepherd_pru

## 0.9.3

- herd - bugfix for sending Task to sheep
  - always convert to file now
  - ByteIO and StringIO seems broken on some py versions - stream gets corrupted
- sheep - emu / hrv
  - allow custom samplerate for power-tracing - data will be binned by mean() the samples
  - allow to record only power (U * I)
  - **Caution**: resampling IV-Samples with that method might lead to faulty results for target-voltages that are not constant (Sum(U * I) != Sum(U) * Sum(I))

## 0.9.2

- update all links and referenced for moving repos to `nes-lab`
- herd & sheep: transform version into own command
- herd & sheep: allow config be pickled, repickled
  - 10 MB YAML Testbed-tasks takes 350 s to load on sheep
  - that 10 MB has same size as pickle, but loads in .5 s
  - Models get wrapped, dumped to dict and platform-dependant pathlib.Path get replaced by string
- update to gnupru 2025.05
- herd-tool
  - now looks for herd.yaml instead of .yml
  - allow quiet run_task()
  - sort output before it gets printed
- sheep - tracers are now properly disabled (run-conditions were messed up before)
- py-ecosystem - rename logger to log to avoid name-collision
- various small improvements and fixes
- **tested**: pytest sheep, pytest herd windows

## 0.9.1

- adapt to latest naming-changes in core-lib
  - established `ivsurface` and `ivtrace` instead of curves and sample
  - use `Reader.read()` instead of `.read_buffer()`
  - use `Reader.CHUNK_SAMPLES_N`, `Reader.chunks_n`, instead of .buffer_xyz
  - use `UartLogger` instead of #Tracer
- programmer: detect and handle hanging startup by forcing retry
- `GPIOTracer` - implement masking
  - sheep adapts mask to current cape and writes it to PRU
- sheep: emu & hrv mute / avoid some false warnings right after end of experiment
- herd: improve config-finding -> [see doc](https://nes-lab.github.io/shepherd/tools/herd.html#static-config)
- doc: rip out documentation for public instance -> <https://nes-lab.github.io/shepherd-nova/>
- workflows: general improvements
- **tested**: pytest sheep, pytest herd linux & windows, emu with all major vsrc, stress test programmer
- **outdated**: Py VSrc shared lib, most of doc,

## 0.9.0

The main motivation was the replacement of the flawed segmented ring-buffer to a) remove a performance-bottleneck and b) increase reliability.
This unlocked and triggered a lot of other improvements in both regards.

- Buffer replacement
  - old system: 64x 0.1 s segments, bidirectional, 2^14 embedded gpio-events in each segment
  - new: input, output, gpio and utilization has their own buffer
  - input buffer is now also automatically cached in a 64kB OCMC-Section. This allows PRU0 to fetch data itself, but the kernel module must fill it in time (8x 10ms sections) otherwise the PRU has to access the (slow) RAM (reads could be stalled up to 7 us for 8 byte)
  - lots overhead is removed from PRU (more consistent sample-duration), a buffer exchange on the old firmware could cause utilization of >110%
  - kernel module is able to fill OCMC-Cache even with high CPU load! and task overhead is rather small (<5% load)
  - find sweetspots for buffersizes to maximize GPIO-Recording, but don't harm normal operation. RAM-Area is limited to 48 MB, where GPIO now takes 32 MB instead of initially 10
  - added loopback-unittest: fileInp - py - ram - cache - pru - ram - py - fileOut
  - cached buffer is fully verified (correctness via loopback, high load scenario, overhead-estimation on all sub-systems)
- GPIO-Recording
  - gpio-recording is consistent now (race condition in software-mutex), closes #57
  - as GPIO-Sampling-Rate is higher than recording-capability, the system senses back-pressure and drops gpio-samples if buffers are about to overflow
  - worst read-speed was ~ 120 kHz before (1.75 MHz mean, 1.9 MHz max) because PRU1 had to fetch input-buffer for PRU0
  - just READ: min 1.429, mean 2.26, max 2.976 MHz (new sync and util1-stats)
  - always WRITE: min 1.152, mean 1.605, max 1.701 MHz, 112 ns check, 172 ns write
  - pru1 reports 704 ns as worst loop (1.420 MHz), without debug 660 ns (1.515 MHz)
- vPowerSource
  - Emulation from ivsamples uses now 78 % PRU0 (mean), at most 80 % (max)
  - emu with harvesting (from IVSurface) uses 86 % PRU0, at most 89 % (max)
  - add prototype of battery-model to PRU and also integrate config into shared RAM
  - vharvester - improve similarity to VOC-search by jumping to VOC
- timesync
  - overhaul with big performance improvements, includes an accompanying simulation (in kernel-source) and behaves very similar in reality, fixes #19
  - PI-Algorithm with proper warning via kernel logs (adaptive tuning - 3 stages of accuracy - via error-boundaries)
  - timesync on hardware-level has reached lower boundary as ktime_get_real(), the fastest way to get the time, takes 332 ns
  - PRU uses timer-compensation to slow-down/speed-up (clock-skew with bresenham-algo)
  - improve initial sync for quicker convergence
  - timestamp handling of PRU is supervised by kMod (warn & correct)
  - fix unequal ChipSelect-distance on sync-wrap
- extend Warning-System with the goal to supervise and self-diagnose every critical element during operation
  - timesync: PTP, PHC2SYS and Sys-to-PRU-sync is recorded and faulty states are detected and reported as warning
  - for lab-use NTP is also recorded
  - PRU: utilization of mean and max loop-duration is recorded and broken real-time-condition is reported
  - System-Stats are recorded: CPU-Util, NW-rates, IO-rates, RAM-usage
  - kernel and sheep logs are also recorded
  - PRU errors get reported up the chain and unplanned restarts trigger exceptions
  - if possible the exact timestamps from the reporting services are used
  - buffer-supervisor to detect backpressure, overflows (writer overtakes reader), harmed canaries
  - experiment-supervisor to detect if recorder missed start or ended too early
  - canaries (4 in buffers, 12 in shared memory)
- PRU
  - more direct memory access (before it had 2 layers of pointer-translation)
  - overhaul of state-machines, remove mutexes
  - clean up build system
  - unify message-system
  - cores record their own util-stats
- KernelModule
  - more correct and modern usage of kernel-API
  - cleaner start/stop of submodules
  - periodically check canaries
  - access and fill-routines for OCMC-cache (fast intermediate buffer)
  - bind io-mem without cache
- PythonSheep
  - more modular code (most files now < 500 LOC)
  - new data-flow: source dictates the chunk-size, the sink deals with it (or complains early)
  - progress-bar during filling initial buffer and during experiment
  - buffers get monitored to detect back-pressure (and react to it)
  - detector for buffer overflows and possible blind spots during detection (low polling rate)
  - optimize write operation for GPIO - resulting in 3x more throughput - from 9M Events to ~ 26M in 60 s
  - Benchmark writing full gpio-load, with lots of discarded buffer-segments
    - full-lzf, 60s, 13.3M GPIO, 105 MB
    - gpio-None, 60s, 22.6M GPIO, 257 MB
    - full-None, 60s, 26.0M+ GPIO, 356 MB, all on external uSD (36M discarded)
  - repaired unittests
  - make set_stop() & set_start() safer, less prone to raise
- GitHub-Actions
  - also test herd on windows & macOS
  - extend tests to python 3.13
  - release via tagging
  - more modular, sub-jobs getting triggered by action
  - prepare release to pypi via trusted publishing

## 0.8.5

- sheep bugfix that prevented clean exit after execution (unhandled filled queue did not release thread)
- hw-designfiles - add cape 2.5e & move prior capes to `_deprecated`

## 0.8.4

- sheep programming needed some improvements
  - bugfix - don't realign nrf-hex-file with 16bit address limit
  - workaround - reduce default data-rate for programming (500k to 200k)
  - bugfix - properly report programming errors (write-error, verify, parsing was not reported correctly)
  - ihex - added remaining 3 of 6 command-types of intel hex
  - ihex - corrected calculation of Extended Segment Address
  - ihex - more detailed error-reporting in python (including line-number)
  - ihex - full 32bit address-space should now be usable (was limited to <64k before)
  - ihex - detection of malformed command records
  - ihex - detection of unknown commands (throw error)
  - error-reporting did not detect a pru-restart
  - programmer now retries 5 times before failing
    - also the data-rate gets reduced by ~~20~~ 40 % after each failed attempt
- sheep
  - now logs usage (timestamp, sub-command i.e. `run`, total runtime)
  - `shepherd-sheep eeprom read -f` prints full data-model
  - `shepherd-sheep eeprom read -r` prints only hardware revision of cape
  - small optimizations (fail early, but avoid exception; avoid code duplication)
- herd
  - fix bug on Windows OS while distributing files
  - use PurePosixPath for all remote paths (better cross-compatibility)
  - some run_cmd() executions have been silenced (from info to debug-level)
  - `shepherd-herd retrieve` now alternatively takes local task/job-file and fetches embedded paths
  - `shepherd-herd retrieve` does not add hostname to filename if already present
  - `shepherd-herd alive` had a bug and reported the opposite
  - `shepherd-herd status` now also reports last testbed-usage as timestamp and timedelta
- python
  - avoid os-package if pathlib can handle it
  - avoid sys.exit() if click.context.exit() is available
- hw-designfiles - add cape 2.5d & move prior capes to `_deprecated`
- ansible - avoid updating kernel
- **tested**: pytest sheep, pytest herd linux & windows

## 0.8.3

- setup
  - fix ambitious removal of ciphers for secure host
  - test and adapt to raspberry pi OS
  - create smaller playbook to redeploy roles (`dev_redeploy_roles.yml`)
- herd
  - fix StringIO-Bug
- timesync: improve configuration for client and server
- sync analysis: move to `software/debug_analyze_time_sync` and also add CLI
- vsrc comparison: move to `software/debug_compare_vsrouces`
- py
  - fix > 100 linting error
  - improve exception-system
  - make compatible with latest core-lib 2024.11.3
- pru
  - extend error-system
  - refactor and fix messaging-system
- **tested**: pytest sheep, pytest herd, playbook dev_rebuild_sw.yml

## 0.8.2

- PRU now gets partially zeroed buffer-segments
- PRU had a race-condition with a loose mutex resulting in keeping old gpio-samples
- python warns on full gpio-buffer (as it can only hold ~16k entries in 100 ms)
- python warns if first or last timestamp of gpio-buffer is out of scope of outer buffer-period
- hw cape - add errata-list
- vsrc - add datatype to determine state-variables
- CalibrationPair - add units
- split pru0-shepherd-fw into hrv & emu -> kModule, shepherd-sheep, playbooks, workflows adapted
- pru-vsource - add feedback to harvester
- pru-harvester - add feedback & extrapolation for cv-harvester
- **tested**: pytest sheep, pytest herd, playbook dev_rebuild_sw.yml

## 0.8.1

- big bugfix release
- sheep
  - limit pru-warning count
  - fix forced stopping of ntp-service
  - improve debug-output
  - fix ingestion of ivsurface / curves (windowsize was not propagated)
  - fix copy of emu-input into shared mem (off-by-one-error)
- herd
  - query for alive status of testbed (all hosts responding)
  - more robust unittesting
  - add automated benchmark in `software\shepherd-herd\test_manual\`
- python in general
  - add progress-bars to long processes
  - remove progress-bar after task finishes (most)
  - don't limit pandas to <v2 anymore
  - prepare for py313
- pru vsourve & harvester
  - fix residue feature
  - remove limiting-behavior of boost-regulator
  - fix calculation of window_size for individual usecases
  - ivcurve - cutout measurements during big step
  - improve code-quality (cleaner fetching of emu-input and special math-functions are easier to understand)
- harvesting ivsurface / curves
  - fix max age of samples
  - improve initial interval_step to intake two whole curves of the IVSurface before reset
  - improve VOC-harvester
- python module "shepherd-pru" interfaces pru-c-code via ctypes
  - harvesting & emulation can be done
  - benchmarking revealed some bugs
- remove cython-playground (in favor of ctypes-implementation)
- ansible: remove py-packages before install
- extend ruff and fix ~ 200 linting-errors
- **tested**: pytest sheep, pytest herd, playbook dev_rebuild_sw.yml

## 0.8.0

- linux
  - ~optimize for real-time kernel~, moved to branch
  - make phc2sys & ptp4l more reliable
  - test and optimize for debian 12.6 bookworm
    - harvest cpu-usage drops from 69% (py310) to 61% (py311)
- kernel-module
  - cleanup, optimize
  - more futureproof (use ktime_get_X() instead of getnstimeofday())
  - remove mutex (seems to have deadlocked sometimes)
  - fix hrtimer_forward()-usage (source for instability)
  - more const-correctness
  - can now change firmware of both PRUs
  - more pru-messages are handed to python (for logging)
  - warn/error if sync-config is wrong
- python
  - reduce load by 50 % (omit timestamps & change compression)
  - IV-Stream -> add meta-data for stored buffer-segment
    - meta: buffer-timestamp, sample-count, pru-util mean & max
    - this can reconstruct timestamp-stream after the measurement
  - refactored h5writer into smaller modules (monitor and recorder threads)
  - added monitors for uart, pru-usage, ptp-status
  - replaced setup.cfg by pyproject.toml with ini2toml
  - added heartbeat-messages during operation
  - fix launcher - was misbehaving with 100% cpu-usage
  - added watchdog-reset service - functionality was in launcher before
  - reduced ram-usage of services
  - removed scipy-dependency (less ram usage, faster startup)
  - disable NTP before starting a measurement
- herd
  - resync - give info about time-diff
  - improve interpretation of sheep-exit-codes
- ansible
  - major overhaul
  - more removed packages during cleanup
  - safer kernel-downgrading
  - faster code
  - safer firmware-removal
  - disable unwanted services
- toolchain: replace isort, black, flake8, pylint by ruff
- debug
  - add option to generate kernel gpio edges (`trigger_loop_callback()` in `pru_sync_control.c`)
  - allow analyzing recorded gpio sync traces (`software/debug_analyze_time_sync`)
- update floorplan of testbed
- add tooling to allow analyzing timesync-behavior (software/debug_analyze_time_sync)
- add current hardware design files
- major overhaul documentation
- **tested (fully)**: pytest sheep, pytest herd, ansible install
- ready-to-use image will be created - look in getting-started guide

## 0.7.1

- python
  - speed improvements, linting, simplifications
  - optimize for py310..py312
  - safer sheep-shutdown
  - fully type-hinted
  - more error-catching
  - more responsive monitor-threads
  - identify and try to avoid deadlocks and infinite loops
- improve timesync reliability (phc2sys & ptp4l)
- forbid unsafe ssh cypher
- update deps

## 0.7.0

- pru-firmware:
  - improve blind-spots of gpio-sampling
  - fix compiler warning (cgt & gcc)
  - [measure timings](https://github.com/orgua/shepherd-v2-planning/blob/main/scratch/pruBenchmark_2023_10.md)
  - bugfixes
- sheep
  - refactoring of monitors
  - repair ptp & dmesg / kernel logging
  - repair uart-monitor
  - allow to record stdout of sheep
  - set gpio-direction to input for now
  - redo logging-system
- herd
  - more reliable (needs to enter context now)
  - tests availability of nodes / sheep
  - redo logging-system
  - refactor
  - improve doc
  - more functionality in herd-class
- doc
  - improve details
  - add info about testbed and subprojects
- ansible
  - tweaks, speedups
  - fixes
  - (timesync) services are now more reliable
  - update kernel version
  - lots of linting
  - script to activate emmc-flasher
- cal
  - lots of tweaks and fixes
- **tested**: ansible-installer, herd, sheep

## v0.4.5 - 2023.08.23

- add option to build an inventory
- herd, sheep, cal-tool: fully integrate shepherd-core
- sheep
  - improve exit behavior
  - various small improvements, refactorings
  - speed-improvements through tracing
- ansible:
  - safer pipes
  - bugfixes
- pru-programmer: bugfixes, add direction pin, test with new target
- integrate other shepherd-projects as submodules
- ubuntu 22.04 now default distribution for sheep (py 3.10)
- cal-tool uses typer for cli now
- **tested**: shepherd-sheep & -herd

## 0.4.4 - 2023.02.26
