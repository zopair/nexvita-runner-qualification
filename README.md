# NEXVITA runner qualification

Question: can a GitHub-hosted Ubuntu runner be the real host for the NEXVITA
field trial, before considering a personal machine or a cloud VM?

**Verdict: qualified as a disposable, single-session lab. Not qualified as a
persistent host.**

Everything below was observed, not assumed. Two workflows produce the evidence,
both in `evidence/`:

| Workflow | What it does |
| --- | --- |
| `.github/workflows/qualify.yml` | environment and service qualification, plus the phase 1 privilege gate |
| `.github/workflows/phase2.yml` | the H01-H21 scenario campaign |

Runs behind this document:

- [50014914422](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50014914422) - first attempt. Its plain-process probe hit the systemd unit still listening on port 8000, so the "plain process" measurement in it is not valid. Kept as a record.
- [50015270512](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50015270512) - the corrected environment measurement.
- [50019169645](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50019169645) - the phase 1 privilege gate, evidence in `evidence/phase1/`.
- [50019741717](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50019741717) - the H01-H21 campaign, evidence in `evidence/phase2/`.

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

## Phase 1 - privilege separation (hard gate)

The first design granted `contents: write` to the whole workflow, let `actions/checkout`
persist that credential in git config, and ran the service with no `User=`, so it ran as
root. Running service code as root with write credentials in the workspace is exactly the
combination this lab must not carry into fault injection. The workflow was restructured
and the gate was proved by observed output, not by a green run
([run 50019169645](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50019169645), evidence committed at `f75f61df`).

| Requirement | Observed proof |
| --- | --- |
| The service job holds no write token | `permissions: {}` at workflow and job level, read back from the running definition inside the job; no `actions/checkout` at all, so nothing persists a credential; `GITHUB_TOKEN` absent from the job environment; the runner's `ACTIONS_RUNTIME_TOKEN` returns 401 from `api.github.com` (`evidence/phase1/01`) |
| The service runs as an unprivileged dedicated user | uid 1002 `aitrack`, own group, `/usr/sbin/nologin`, no sudo; unit carries `User=aitrack`, `Group=aitrack`, `NoNewPrivileges=yes`, `ProtectSystem=strict`, `PrivateTmp=yes`; `MainPID` owned by `aitrack`, `/proc/PID/status` Uid 1002 (`evidence/phase1/02`, `05`) |
| No token or credential reaches the service | zero token-shaped entries in `/proc/PID/environ`, `systemd Environment=` empty, no credential file readable from that side, `git push` as that user fails `No anonymous write access` (`evidence/phase1/06`) |
| The service version is pinned | cloned and checked out at `2293f2f0f6fa522a1959464a5d14b5b0ecd88e46`; `HEAD == pin` is asserted and the job fails on a mismatch (`evidence/phase1/03`) |
| Evidence publishing is separate and runs no service code | `publish` job (`contents: write` only) downloads the artifacts and commits; its own evidence shows no lab user, no `/srv/lab`, no uvicorn, no listener (`evidence/phase1/09`); `state-after-the-lab-job` confirms the same for a fresh VM (`evidence/phase1/08`) |

What the service user can do: write inside `/srv/lab`, run its own interpreter, call the
service on 127.0.0.1. What it cannot do: sudo, write `/etc`, read `/etc/shadow` or
`/etc/sudoers`, write a unit file, stop the unit, signal PID 1 (`evidence/phase1/06`).

One real finding from that run: the hosted image ships `/usr/local/bin` as `drwxrwxrwx`,
so an unprivileged shell could plant a binary in a `PATH` directory. The lab now sets it
to `0755` before starting anything, after which the same write is denied
(`evidence/phase1/02`, `06`). The service process could not write there in either case:
`/usr` is read-only in its own mount namespace.

## Phase 2 - H01-H21 campaign

[Run 50019741717](https://github.com/zopair/nexvita-runner-qualification/actions/runs/50019741717)
ran the NEXVITA scenarios inside the disposable VM, under the same isolation as phase 1:
no token in the campaign job, an unprivileged user, NEXVITA cloned read-only at
`2551d852d3f74c9b78d2c71ce88242f5b5fdf9a5`, 420 s per scenario, one retry only when an
attempt produced no bundle, leftover-process cleanup after every scenario, and the
independent verifier run on every bundle. Evidence is published by a separate write job.

The harness classified the environment from its own evidence as `LINUX_HOST` (3 host
indicators, 0 container indicators, confidence medium) and recorded one unsupported
capability: privileged observation (`CapEff` is zero, so no ptrace and no other users'
processes).

565 trials, classified from the bundles and the verifier rather than from the workflow's
exit status:

| Class | Count | Scenarios |
| --- | --- | --- |
| SUCCESS | 16 | H01, H04, H05, H06, H07, H09, H10, H11, H12, H13, H14, H15, H16, H17, H19, H21 |
| FAILED | 5 | H02 (29/30), H03 (29/30), H08 (29/30), H18 (9/10), H20 (13/15) |
| REFUSED | 0 | - |
| NOT EXECUTED | 0 | - |

- H02, H03 and H08 each missed one trial with the right observation made but the trial
  recorded `FAILED` (H02: `detected_process_dead` true, status `FAILED`).
- H18 missed one of ten on `all_passed`.
- H20 missed two of fifteen (`peak_within_limit` true, `recovered` false) and its bundle
  also failed independent verification: `incident_stages_present` is missing the
  `evidence`, `contain`, `restore`, `verify_state` and `restart` stages for
  `INC-H20-H20-T003` and `INC-H20-H20-T013`.

NEXVITA was left untouched: `HEAD` equals the pin, `status --porcelain` and `diff` are
empty, no process was left behind and no unit was installed (`evidence/phase2/06`).
`ai-engineering-track` was not part of this campaign.

One NEXVITA defect, recorded rather than worked around by editing NEXVITA: the documented
`verify_results.py results/<run-id>` form fails, because it forwards a positional path to
a CLI that requires `--run-dir`. The campaign calls
`python -m nexvita_evidence_verify.cli --run-dir ...` instead.

This is a rehearsal. A passing scenario here is not proof of healing on a production host.

## What is qualified

- A real Ubuntu 26.04 VM with systemd as PID 1, working dbus, journald and
  passwordless root, provisioned fresh per job
- Running the unmodified ai-engineering-track FastAPI service under a real
  systemd unit, and under plain-process supervision
- An independent process-level health monitor that can see an outage and a
  recovery
- Full reproducibility: two workflow files, one commit, the same environment
  every time, $0 for a public repository
- Privilege separation that survives inspection: no write token in the job that runs
  service or scenario code, an unprivileged service user, a pinned service commit, and
  evidence published by a separate job that runs no service code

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
- **Privileged observation.** `CapEff` is zero on the runner: no ptrace, no other
  users' processes. Anything that needs to inspect outside its own processes cannot
  run here, and H19 records that as an unavailable capability rather than a pass.
- **Five scenarios did not pass.** H02, H03, H08, H18 and H20 each have trials that
  missed their recorded expectation, and H20's bundle also failed the independent
  verifier. Those are results, not lab artefacts, and they need either a fix in NEXVITA
  or a recorded acceptance before any production claim.

## Cost

Standard GitHub-hosted runners on a public repository are free and do not draw on
included compute usage ([GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)).
The four runs used roughly fifteen minutes of runner time and no artifact storage:
evidence is committed, not uploaded for the long term. The repository, the workflows and
the evidence cost nothing.

## Re-running

- `runner-qualification` (`qualify.yml`): Actions -> runner-qualification -> Run workflow.
  It creates an unprivileged service user, clones the service at the pinned commit,
  runs it under a systemd unit as that user, probes what the user and the process can
  reach, and uploads its evidence as an artifact. The `publish` job commits it to
  `evidence/phase1/`. The job that runs the service holds no token and never checks
  this repository out.
- `nexvita-scenario-campaign` (`phase2.yml`): Actions -> nexvita-scenario-campaign -> Run
  workflow. It clones NEXVITA read-only at its pinned commit, runs H01-H21 with a time
  bound and cleanup per scenario, verifies every bundle, classifies each scenario, and
  the `publish` job commits it to `evidence/phase2/`. It touches no other repository and
  modifies nothing in NEXVITA.
