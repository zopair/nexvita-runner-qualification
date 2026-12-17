# NEXVITA runner qualification

Question: can a GitHub-hosted Ubuntu runner be the real host for the NEXVITA
field trial, before considering a personal machine or a cloud VM?

**Verdict: qualified as a disposable, single-session lab. Not qualified as a
persistent host.**

Everything below was observed, not assumed. Evidence files are in `evidence/`,
produced by `.github/workflows/qualify.yml`. Two runs were made:

- run [50014914422](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50014914422) - first attempt. Its plain-process probe hit the systemd unit still listening on port 8000, so the "plain process" measurement in it is not valid. Kept as a record.
- run [50015270512](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50015270512) - the corrected measurement, and the one the verdict rests on.

## 1. What the runner actually is

| Indicator | Value |
| --- | --- |
| `uname -a` | `Linux runnervmee2he 7.0.0-1024-azure #25-Ubuntu SMP ... x86_64` |
| `/etc/os-release` | `Ubuntu 26.04.1 LTS` (resolute), `ImageOS=ubuntu26`, `ImageVersion=20261129.15.1` |
| DMI | `sys_vendor: Microsoft Corporation`, `product_name: Virtual Machine`, `product_version: Hyper-V UEFI Release v4.1` |
| CPU | `INTEL(R) XEON(R) PLATINUM 8573C`, 4 vCPU, flag `hypervisor`, `Hypervisor vendor: Microsoft`, `Virtualization type: full` |
| `systemd-detect-virt` | `microsoft` (exit 0) |
| `/proc/1/comm` | `systemd` |
| `/proc/1/cmdline` | `/sbin/init` |
| `/proc/1/cgroup` | `0::/init.scope` |
| job process cgroup | `0::/system.slice/hosted-compute-agent.service` |
| `/.dockerenv` | absent |
| `/run/.containerenv` | absent |
| `mount` root | `/dev/sda1 on / type ext4` (block device, not an overlay) |
| job user | `uid=1001(runner)`, groups `adm, users, docker, systemd-journal` - not root |
| `uptime` at job start | `up 0 minutes` |

A real Hyper-V virtual machine, not a container, booted fresh for the job.

## 2. systemd as PID 1

- `systemctl --version` -> `systemd 259 (259.9-0ubuntu0.1)`
- `systemctl is-system-running` -> `starting`, exit 1, 11 s after boot (boot still finishing; it is answering, not failing)
- `systemctl --user is-system-running` -> `running`, exit 0
- `systemctl list-units --type=service` -> 18+ units, including `dbus.service`, `docker.service`, `containerd.service`, `chrony.service`, `hosted-compute-agent.service`
- D-Bus available: `/run/dbus/system_bus_socket` present, `busctl list` answered, `dbus-send --system ... ListNames` returned a method return
- `journalctl` returns real entries
- `ps -p 1` -> `1 0 root systemd /sbin/init`

systemd is PID 1 and actually running, so unit supervision is real, not emulated.

## 3. sudo and privilege

```
sudo -n true              -> exit 0
sudo -n id                -> uid=0(root) gid=0(root) groups=0(root)
sudo -l                   -> (ALL) NOPASSWD: ALL
write to /usr/local/bin   -> exit 0
copy unit to /etc/systemd/system -> exit 0
sudo systemctl start definitely-not-a-unit
  -> Failed to start definitely-not-a-unit.service: Unit definitely-not-a-unit.service not found.  (exit 5)
apt                       -> apt 3.2.1 available as root
```

The tester is a full root on a disposable VM. That is the whole privilege
boundary: root inside this VM for the life of the job, nothing outside it.

## 4. The real service, both ways

Service source: `github.com/zopair/ai-engineering-track` at commit
`2293f2f0f6fa522a1959464a5d14b5b0ecd88e46`, cloned read-only and not modified.
Python 3.14.4, fastapi 0.168.1, uvicorn 0.58.0 in a venv.

As a systemd unit (`/etc/systemd/system/aitrack.service`, `Type=simple`,
`ExecStart=.../uvicorn aitrack.service:app --host 127.0.0.1 --port 8000`):

```
systemctl is-active   -> active (exit 0)
systemctl status      -> Active: active (running); Main PID: 2337 (uvicorn)
                         CGroup: /system.slice/aitrack.service
journalctl -u         -> Started aitrack.service ... GET /health 200 OK
GET /health           -> {"status":"ok","version":"1.0.0","retriever":"bm25",
                         "chunks":16,"llm":"extractive-offline-v1",
                         "llm_mode":"offline"}  http_code=200
listener owner        -> users:(("uvicorn",pid=2337))   (the unit's Main PID)
systemctl stop        -> inactive (exit 3), port 8000 free
```

As a plain background process (`nohup ... &`):

```
uvicorn pid=2385, process alive: yes
GET /health           -> same body, http_code=200
listener owner        -> users:(("uvicorn",pid=2385))
POST /rag             -> 200, cited answer from corpus/02_warranty_policy
```

## 5. Independent monitor

`monitor/health_monitor.sh` is a separate bash process. It knows one thing: the
URL. It does not import, call or share code with the service.

20 checks, 2 s apart, while the service was killed at check 5 and restarted
before check 11:

```
08:57:42Z check=1  http=200
...
08:57:48Z check=4  http=200
08:57:50Z check=5  http=000   <- service killed
08:57:52Z check=6  http=000
08:57:54Z check=7  http=000
08:57:56Z check=8  http=000
08:57:58Z check=9  http=000
08:58:00Z check=10 http=000
08:58:02Z check=11 http=200   <- restarted
...
08:58:20Z check=20 http=200
```

It observes the service rather than echoing it: it caught the outage and the
recovery on its own.

## 6. Real limits

Observed in the job:

- 4 vCPU, 15 GiB RAM (3 GiB swap), 145 GB disk with 87 GB free
- open files 65536, max user processes 58109
- `docker` and `/var/run/docker.sock` present (user in `docker` group)
- outbound internet works (`api.github.com` 200, `pip install` from PyPI)
- one VM per job: `uptime` 0 minutes at start; the follow-up job found no marker
  file, no pid file, no listener on 8000 and no uvicorn process
- hostnames come from a recycled pool (`runnervm5g69j` appeared in run 1 job 1
  and run 2 job 2), so hostname is not an instance identity

Documented caps ([Actions limits](https://docs.github.com/en/actions/reference/limits)):

- 6 hours of execution per job, then the job is terminated and fails
- 20 concurrent jobs on the Free plan
- 500 MB artifact storage, 10 GB cache per repository

## What is qualified

- A real Ubuntu 26.04 VM with systemd as PID 1, working dbus, journald and
  passwordless root, provisioned fresh per job
- Running the unmodified ai-engineering-track FastAPI service under a real
  systemd unit, and under plain-process supervision
- An independent process-level health monitor that can see an outage and a
  recovery
- Full reproducibility: one workflow file, one commit, the same environment
  every time, $0 for a public repository

## What is not qualified

- **Persistence.** The VM ends with the job. Nothing survives: no service, no
  process, no /tmp, no unit file. A trial that needs a service that is still up
  tomorrow cannot run here.
- **Duration.** 6 hours per job is the ceiling. Longer trials need either a
  chained sequence of jobs that carry state through the repository, or another
  host.
- **Inbound reachability.** The job gives no endpoint that an outside tester or
  an external monitor could call. Everything is 127.0.0.1 inside the VM.
- **Host-level monitor independence.** Service and monitor are separate
  processes, but they share one VM. A host failure takes both, and there is no
  second vantage point. This meets process separation, not host separation.
- **Stable identity.** No fixed IP, no fixed hostname, no addressable name.
- **Public by construction.** A public repository means every evidence file
  committed here is world-readable. That is fine for environment data, not for
  anything private from the trial.

## Cost

Standard GitHub-hosted runners on a public repository are free and do not draw
on included compute usage ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
Two runs used about three minutes of runner time and no artifact storage
(evidence is committed, not uploaded). The repository, the workflow and the
evidence cost nothing.

## Re-running

Actions -> runner-qualification -> Run workflow. The workflow clones the service
read-only, collects evidence into `evidence/`, and commits it back with the
job's own token (`contents: write`). It does not touch any other repository and
runs no fault scenario.
