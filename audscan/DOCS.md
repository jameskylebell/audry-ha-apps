# Installation and updates

Install **AudScan** from the approved Home Assistant repository on amd64. Leave recording disabled until the private profile, device, data transfer and rollback checks are complete. Never run two writers against the same data or two motion publishers.

## Configuration

- Set gpsd_host to the exact internal Supervisor hostname of the installed positioning service. Specify the receiver path in device exactly as reported by that service. The client uses GPSD JSON WATCH on TCP 2947. It has no direct hardware access.
- Install the operator-maintained site.json in the private app configuration directory. Use owner root, group 10001, mode 0440. It binds the existing sensor, script and archive identities, expected digests and local replay preferences. Keep the directory private. No credentials belong in the catalog or options.
- For an authorized archive installation retain the private secrets.yaml and nas-trust.json unchanged with their existing ownership and permissions. No storage writes are permitted solely by enabling the app.
- Preserve the commissioned options. Leave diagnostics, sample and legacy capture switches disabled. After approved handover, enable live_enabled and recording_enabled once, automatic startup and watchdog. Enable archive_enabled only for an authorized archive. Keep automatic updates off.
- Normal departure requires the existing travel readiness signal and validated movement. There is no manual per-trip recording step. Missing values remain unknown. Check storage and recovery failures while parked.
- Open the app through **Open Web UI**. Use the generated ingress entry for this installed identity. Select sensor cards, zoom or pan, and play the selected trip. Archive replay requires the storage gates to be satisfied.
- For later versions use the native Home Assistant update interface in an approved parked maintenance window. Preserve a verified backup. Do not uninstall an earlier app or its data during identity migration.

Motion indications, estimates and notifications cannot establish safe travel. Always check the vehicle independently.

## Offline import

With the app stopped, use the commissioned migration tool to stage a private snapshot named migration in the app configuration folder. This requires the protected site profile. Keep live acquisition, recording and archive disabled. Start once and check the log for the verified trip and sample counts. Compare with the source backup. While staged, editing and live startup are blocked. An existing destination must match byte for byte. Stop and remove only the verified staging file before enabling normal operation. Keep the original app stopped during handover and retain its data for recovery.
