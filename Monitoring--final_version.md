# Monitoring: Telegraf on dh5 and the BlueField-3

The documented telemetry path ([Documentation/otel.md](https://github.com/opiproject/lab/blob/main/Documentation/otel.md)):

**Telegraf → OpenTelemetry Collector (`172.22.0.1:4317`) → Prometheus (`:9091`) → Grafana (`:3000`).**

I restored that path and confirmed it end to end. After the dh5 reinstall I restored Telegraf on the host again. Each section below is **how → exact commands → what I found**.





---

## Addresses

| Machine | Login | Role |
| --- | --- | --- |
| Management | `ssh root@172.22.0.1` | Collector, Prometheus, Grafana. Prompt `root@mgmt` |
| dh5 | `ssh -o ServerAliveInterval=30 opi@172.22.1.5` | Dell host. Telegraf host label `dh5`. After the 2026-10-26 rebuild the user is `opi`, not `root` |
| BlueField-3 | `ssh ubuntu@172.22.3.5`, or from dh5 `ubuntu@192.168.100.2` | DPU. Hostname `dh5bf3`. Old `172.22.222.3` is unused |

Connect the F5 VPN first. Passwords are in 1Password. Grafana (`http://172.22.0.1:3000`) has anonymous admin access (`grafana/grafana.ini`); Prometheus is `http://172.22.0.1:9091`.

---

## Checklist answers (what I actually checked)

### 1. Is there an active monitoring server anywhere?

**Yes — TESTED.** On `172.22.0.1` (`root@mgmt`).

**How / what I found:** on 2026-10-22 that host had no Docker and ports 13133 / 9091 / 3000 were closed. I installed `docker.io` 29.1.3 + Compose 2.40.3 and started a **monitoring-only** compose at `/root/lab` (not the full lab file):

| Container | Image | Port on 172.22.0.1 |
| --- | --- | --- |
| `lab-otel-gw-collector-1` | `otel/opentelemetry-collector:0.92.0` | 4317, 13133, 8889 |
| `lab-prometheus-1` | `prom/prometheus:v2.48.1` | 9091 |
| `lab-grafana-1` | `grafana/grafana:10.2.3` | 3000 |

Health **TESTED 2026-10-28**: collector `"status":"Server available"` (`upSince` 2026-10-22), `Prometheus Server is Ready.`, Grafana `"database":"ok"` / `10.2.3`. Containers **Up 5 days** (same images as 2026-10-22). Prometheus scrapes only `otel-gw-collector:8888` / `:8889` — it does **not** scrape dh5 or BF3 directly.

```bash
curl -sS -m 5 http://172.22.0.1:13133         # collector
curl -sS -m 5 http://172.22.0.1:9091/-/ready   # Prometheus
curl -sS -m 5 http://172.22.0.1:3000/api/health # Grafana
```

### 2. Is Telegraf running? Which config, from where?

**dh5: TESTED 2026-10-27** (after the reinstall). The container is up and its log reads:

```
Starting Telegraf 1.31.3
Loaded inputs: cpu mem
Loaded outputs: opentelemetry
Tags enabled: host=dh5
```

The config is `/root/telegraf.d/telegraf.conf`, **written on the box** — it is not a repo file.

**BF3: TESTED 2026-10-28** (Prometheus still has `mem_free{host="dh5bf3"}`; last container inspect was 2026-10-25). Same config path, host label `dh5bf3`.

The config I used on both (cpu + mem → OTEL):

```toml
[[inputs.cpu]]
  percpu = true
  totalcpu = true
[[inputs.mem]]
[[outputs.opentelemetry]]
  service_address = "172.22.0.1:4317"
```

**REPO — do not assume the BF2 example applies to BF3:**

| Source                           | What it actually does                                                                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hardware/dh5/README.md`         | `docker run … -v ./telegraf.d/telegraf.conf:…`. There is **no** `telegraf.d/telegraf.conf` in the repo. The command fails unless the file was created on disk                         |
| `ansible/monitoring.yml`         | `hosts: hostservers,tgens,DPUs` (includes `dh5` and `bf3`); copies `telegraf.d` to `/root/telegraf.d`, starts `telegraf:1.31`, `restart_policy: always`. **I have not run this play** |
| Same play, NVIDIA extras         | `when: inventory_hostname == 'bf2'` only — **does not run for `bf3`**                                                                                                                 |
| `telegraf.conf.bf2`              | BF2 Redfish `https://172.22.4.2`. Do **not** point this at BF3                                                                                                                        |
| Generic `/root/telegraf.d` mount | Whole dir → `/etc/telegraf/telegraf.d`, which still contains `telegraf.conf.bf2`; if the play runs as-is, dh5/bf3 may also load the BF2 file                                          |
| Redfish env                      | `REDFISH_HOST` = `inventory_hostname + 'bmc'`. **`dh5bmc` does not exist**; live iDRAC is `172.22.2.5`                                                                                |
| Output                           | `telegraf.d/output.conf` → `outputs.opentelemetry` `172.22.0.1:4317`                                                                                                                  |

### 3. How is monitoring restored after a reinstall?

**dh5: TESTED 2026-10-27.** A host wipe removes Docker and Telegraf; nothing in Ubuntu or DOCA-Host puts them back, and `systemctl enable rshim` does not start Telegraf. A BF-Bundle flash removes DPU Telegraf the same way.

**What I found:** I reinstalled Docker, wrote the conf, and ran the container (commands below). About 30 s later Prometheus returned `mem_free{host="dh5"}` again. `ansible/monitoring.yml` is the intended automation; until `dh5bmc` exists and a BF3-specific conf exists, the manual `docker run` is the path I verified.

### 4. Does Telegraf start automatically?

**Two different questions.**

- **After a reinstall: No.** You must install Docker and start the container again (or run the playbook).
- **After a reboot: configured, not reboot-proven.** The container uses `--restart=always` and `docker` is `systemctl enable`d, so Docker should bring Telegraf back. There is no systemd `telegraf` unit. The task did not require a reboot, so I did not reboot just to prove this.

### 5. Are metrics visible through the management stack?

**dh5: TESTED 2026-10-28.**

```bash
curl -sS -G 'http://172.22.0.1:9091/api/v1/query' --data-urlencode 'query=mem_free{host="dh5"}'
```

**What I found (2026-10-28):** a series via `otel-gw-collector:8889`, `mem_free{host="dh5"} = 129563942912` (~130 GB). Same query on 2026-10-27 was `129932427264`. The `--data-urlencode` form is required; a bare `{host="dh5"}` inside a quoted URL is mangled by the shell and Prometheus returns `parse error: unexpected "="`.

**dh5bf3: TESTED 2026-10-28** — Prometheus `mem_free{host="dh5bf3"} = 25567625216` (~26 GB), same `otel-gw-collector:8889`. Grafana Explore the same day (range 10:33–13:23 UTC) showed four series: `host="dh2"`, `host="dh5"`, `host="dh5bf3"`, `host="tgen1"`.

[image](https://drive.google.com/file/d/10fSwT64xLnHEwvsCPbcP1syjOEoAMogx/view?usp=sharing)

Open Grafana at `http://172.22.0.1:3000` (http, not https) in Safari/Chrome on the VPN Mac — it does not always load inside Cursor.

### 6. Was the dh5 README Telegraf command done?

**Checked — it cannot work as written.** `hardware/dh5/README.md` mounts `./telegraf.d/telegraf.conf`, which is **not** in the repo. 

---

## Restore procedures

### Management server (run on the Mac, from a clone of [opiproject/lab](https://github.com/opiproject/lab))

The monitoring compose used here is `notes/mgmt-monitoring-compose.yml` — it starts only the collector, Prometheus, and Grafana.

```bash
cd /path/to/lab
ssh -o ServerAliveInterval=30 root@172.22.0.1 \
  'apt-get update && apt-get install -y docker.io docker-compose-v2 && systemctl enable --now docker && mkdir -p /root/lab/grafana'
scp notes/mgmt-monitoring-compose.yml root@172.22.0.1:/root/lab/docker-compose.yml
scp grafana/otel-collector-config.yaml grafana/prometheus.yaml grafana/grafana.ini \
  grafana/grafana-datasources.yml grafana/grafana-dashboards.yaml \
  grafana/grafana-dashboard-servers.json grafana/grafana-dashboard-switches.json \
  root@172.22.0.1:/root/lab/grafana/
ssh -o ServerAliveInterval=30 root@172.22.0.1 'cd /root/lab && docker compose pull && docker compose up -d && docker ps'
```

Run `scp` on your Mac. If you are already at `root@mgmt`, those local paths do not exist.

### Telegraf on dh5 (after a reinstall; login `opi@172.22.1.5`, use `sudo`)

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo mkdir -p /root/telegraf.d
sudo tee /root/telegraf.d/telegraf.conf >/dev/null << 'EOF'
[[inputs.cpu]]
  percpu = true
  totalcpu = true
[[inputs.mem]]
[[outputs.opentelemetry]]
  service_address = "172.22.0.1:4317"
EOF
sudo docker rm -f telegraf 2>/dev/null
sudo docker run -d --name telegraf --restart=always --network=host \
  -v /root/telegraf.d/telegraf.conf:/etc/telegraf/telegraf.conf:ro \
  docker.io/library/telegraf:1.31
sudo docker ps --filter name=telegraf
sudo docker logs --tail 20 telegraf
```

Wait ~30 s, then run the Prometheus query above. Expect `Loaded inputs: cpu mem`, `Tags enabled: host=dh5`, and a value for `mem_free{host="dh5"}`.

### Telegraf on the BlueField-3 (same config, use `sudo`)

```bash
ssh -o ServerAliveInterval=30 ubuntu@172.22.3.5
sudo systemctl enable --now docker
sudo mkdir -p /root/telegraf.d
sudo tee /root/telegraf.d/telegraf.conf >/dev/null << 'EOF'
[[inputs.cpu]]
  percpu = true
  totalcpu = true
[[inputs.mem]]
[[outputs.opentelemetry]]
  service_address = "172.22.0.1:4317"
EOF
sudo docker rm -f telegraf 2>/dev/null
sudo docker run -d --name telegraf --restart=always --network=host \
  -v /root/telegraf.d/telegraf.conf:/etc/telegraf/telegraf.conf:ro \
  docker.io/library/telegraf:1.31
```

The Prometheus host label is the DPU hostname (`dh5bf3`), not `bf3`.

---

## Troubleshooting

| What you see | What it means |
| --- | --- |
| All `172.22` timeouts | F5 VPN is down |
| `scp` says the compose file does not exist | The command ran on `root@mgmt`, not on your Mac |
| Grafana does not load inside Cursor | Open `http://172.22.0.1:3000` in Safari/Chrome on the VPN Mac |
| Prometheus `parse error: unexpected "="` | Use `--data-urlencode` |
| `dh5` present, `dh5bf3` missing | DPU Telegraf is down, or has been up under a minute |
| dh5 README `docker run` fails | `telegraf.d/telegraf.conf` is not in the repo — use the config on this page |
| Metrics gone after a host wipe | Expected — reinstall Docker + Telegraf; it does not auto-install |
| Metrics gone after a reboot | Unexpected if `--restart=always` and docker are enabled — check `docker ps` and `systemctl is-enabled docker` |

---