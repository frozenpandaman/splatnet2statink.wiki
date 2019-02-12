splatnet2statink may be configured to run automatically, either as a [cron job](https://en.wikipedia.org/wiki/Cron) or as a [daemon](https://en.wikipedia.org/wiki/Daemon_\(computing\)), or with other services.

**If you run this script automatically, please set it to auto-accept any updates and monitor it regularly.**

## cron

Running splatnet2statink with `-r` uploads any new, unuploaded battles since last run and exits. Schedule this to run at a regular interval or time of day. No more than 50 battles should be played in between runs to prevent loss of battle data.

See [@fetus-hina](https://github.com/fetus-hina)'s [comment](https://github.com/frozenpandaman/splatnet2statink/issues/30#issuecomment-358103518) for more information.

## Daemon

Running splatnet2statink with `-M` causes the script to constantly monitor for new battles in real time. The script runs until an interrupt signal (Ctrl+C) is received or an error occurs (e.g. connection problem, expired cookie).

See [@emaame](https://github.com/emaame)'s [guide](https://emaame.github.io/splatnet2statink_runs_as_daemon.en.html) for more information.

---

See the links below for using splatnet2statink with other services:

### Docker

 * https://hub.docker.com/r/eownis/splatnet2statink/
 * http://logiclover.hatenablog.jp/entry/2018/07/16/193607
 * https://github.com/kamiyaowl/splatnet2statink-docker
 * https://github.com/frozenpandaman/splatnet2statink/pull/36

### AWS Lambda

* https://github.com/issei-m/splatnet2statink-on-lambda