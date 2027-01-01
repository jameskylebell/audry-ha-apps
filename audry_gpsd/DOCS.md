# Audry GPSD

Experimental. Install only with a compatible amd64 host. Set the serial device
to the verified persistent by-id path and select the receiver's existing baud
(4800, 9600, 19200, 38400, 57600 or 115200). One service may own the receiver.
Stop the prior instance and prevent automatic restarts before first start.
Keep protection enabled. No host port is required. Point clients to the
Supervisor-assigned internal hostname on TCP 2947. Restrict access to trusted
clients because GPSD exposes location data without client authentication.

At startup the app continuously collects private cumulative minute aggregates
including speed, timing, uncertainty, satellite and fix quality. No manual
arming is needed. The app uses its own configuration directory under automatic/.
It stores no raw fixes or coordinates there. File times and counts may reveal
movement patterns. Older records roll off after about 16 hours while running.
Each snapshot may summarize up to eight hours. Expiry depends on a healthy
clock and running service. Check for residual data after downtime. Keep this
directory out of exports and backups. To suspend measurements only, create an
empty disabled marker inside automatic/. Removing that marker resumes capture.

Validate fresh fixes at a consumer and check that two successive status
minutes in automatic/status have increasing accepted counts in matching JSON
files. Verify each file against the SHA256 in its name. A service can be
running without capturing. Check recovery while parked and preserve a known
working image, settings and data before upgrades. Leave automatic updates
off. Stop the new service before restoring a previous receiver owner.
No safety-critical use. No equipment control or address lookup.

Third-party licenses are included under /usr/share/licenses, /usr/share/gpsd/doc
and /usr/lib/python3.14/LICENSE.txt. Application code is copyright its authors,
all rights reserved.
