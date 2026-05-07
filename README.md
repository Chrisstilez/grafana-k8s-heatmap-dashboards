# Kubernetes Cluster Heatmap Dashboards for Grafana

A set of three interconnected Grafana dashboards providing single-pane-of-glass Kubernetes cluster monitoring with colour-coded health status and drill-down navigation.

Built from scratch — not imported from Grafana.com or kube-prometheus-stack defaults. Every panel, query, and threshold was designed and tested against a real production Kubernetes cluster.

## What This Is

A traffic-light style monitoring system where every node and pod in your cluster appears as a coloured box — green for healthy, orange for warning, red for critical. Click any box to drill down into detailed metrics for that specific resource.

**The colour system:**

| Colour | Meaning | Action |
|--------|---------|--------|
| Green | Healthy / within thresholds | No action |
| Orange | Warning — approaching limits | Monitor closely |
| Red | Critical — over limit or not ready | Investigate immediately |
| Blue | Completed — Job/CronJob finished successfully | Expected behaviour |
| Grey | No data / metric not found | Check datasource |

## Dashboards

### 1. Cluster Heatmap (Entry Point)

The main dashboard. Shows the entire cluster at a glance across two sections:

**Node Panels (7 panels):**
- **Node Ready Status** — binary health check per node (Ready / Not Ready)
- **Node CPU Usage %** — percentage of allocatable CPU in use per node
- **Node Memory Usage %** — percentage of allocatable memory in use per node
- **Node Disk Pressure** — binary alert when disk usage exceeds ~85-90%
- **Node Memory Pressure** — binary alert when available memory drops below ~100MB
- **Nodes Ready Count** — single number summary of healthy nodes
- **Nodes Not Ready Count** — single number summary of unhealthy nodes

**Pod Panels (6 panels):**
- **Pod Status (Running)** — shows only actively running pods in green
- **Pod Status (Completed)** — shows completed Jobs/CronJobs in blue (not falsely red)
- **Pod Status (Failed)** — shows only truly failed pods in red
- **CPU Usage per Pod (% of Limit)** — how close each pod is to its own CPU limit
- **Memory Usage per Pod (% of Limit)** — how close each pod is to its own memory limit
- **Pod Restarts (Last 1 Hour)** — restart count per pod

### 2. Pod Detail Dashboard (Drill-Down from Pod Click)

Opens when you click any pod box on the heatmap. Shows everything about a single pod across 6 rows:

- **Pod Info:** Text panel showing pod name, namespace, and datasource
- **Pod Health:** Pod Status (stat), Restart Count, Container Status (per container)
- **Resource Gauges:** CPU Usage (millicores), Memory Usage/Requests/Limits (MB)
- **Error State:** CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pending, Failed, Evicted — each as a separate stat panel
- **Network:** Network In (KB/s), Network Out (KB/s) as gauges
- **Disk:** Disk Writes (KB/s), Disk Reads (KB/s) as gauges
- **Trends:** CPU Over Time, Memory Over Time, Container Restarts Over Time as time series graphs

### 3. Node Detail Dashboard (Drill-Down from Node Click)

Opens when you click any node box on the heatmap. Shows 22 panels across 5 rows:

- **Overview:** CPU Usage gauge, RAM Usage gauge, Pods on Node, Pod List, CPU Used, CPU Total, RAM Used, RAM Total, Uptime
- **Resources:** CPU Usage Trend, Memory Usage Trend (time series)
- **System:** System Load, Time Sync
- **Network:** Network Usage (bytes/s), Network Errors, Network Usage (packets/s), Network Total Drops
- **Storage:** FS Usage %, FS Inode Usage %, Reads/Writes by Disk, Completed Reads/Writes, Disk IO/s, Device Errors

## How the Drill-Down Works

```
Cluster Heatmap
  ├── Click any NODE box → opens Node Detail (filtered to that node + datasource)
  └── Click any POD box  → opens Pod Detail (filtered to that pod + namespace + datasource)
```

The selected datasource carries through automatically — if you're viewing datasource A on the heatmap, the detail dashboard opens with datasource A pre-selected.

## Design Decisions

**Why pod CPU and Memory use percentage of limits (not absolute values):**
A pod using 400 millicores is critical if its limit is 500m, but completely fine if its limit is 4000m. By dividing usage by limits, a small pod at 80% of its limit turns red while a large pod at 10% stays green. Same threshold works for every pod regardless of size.

**Why Network and Disk are excluded from the heatmap:**
Kubernetes does not define resource limits for network or disk I/O. Without limits to compare against, any threshold is arbitrary — a database pod doing 2 MB/s is normal, but the same traffic on a logging sidecar is a problem. These metrics live on the Pod Detail dashboard where they provide context through trend graphs alongside pod-specific information.

**Why pod status is split into three panels:**
Using a single panel, completed Jobs/CronJobs appeared red (not ready) alongside actually failed pods. Splitting into Running (green), Completed (blue), and Failed (red) eliminates this ambiguity. The `== 1` filter ensures each panel shows exactly one state with no overlap.

**Why `sum()` not `count()` for node counts:**
Kubernetes reports 3 conditions per node for Ready (true, false, unknown). `count()` counts series (always equals node count × 3 statuses), while `sum()` adds the actual 0/1 values, giving the correct count.



## Prerequisites

- **Grafana** 10.x or newer
- **Prometheus** as a data source
- **kube-state-metrics** — provides `kube_pod_*`, `kube_node_*` metrics
- **node-exporter** — provides `node_*` metrics on each node
- **cAdvisor / kubelet** — provides `container_*` metrics

If you installed `kube-prometheus-stack` via Helm, all of these are already running.

**Verify these metrics exist before importing** (run each in Grafana Explore):

```
kube_pod_status_ready
kube_pod_status_phase
kube_node_status_condition
container_cpu_usage_seconds_total
container_memory_working_set_bytes
kube_pod_container_resource_limits
kube_node_status_allocatable
machine_cpu_cores
```

## Installation

### Step 1 — Import Dashboards

Import in this order (detail dashboards first, heatmap last):

1. **Node Detail:** Dashboards → Import → Upload `dashboards/node-detail.json`
2. **Pod Detail:** Dashboards → Import → Upload `dashboards/pod-detail.json`
3. **Cluster Heatmap:** Dashboards → Import → Upload `dashboards/cluster-heatmap.json`

Select your Prometheus datasource when prompted.

### Step 2 — Update Data Link UIDs

After importing, the drill-down links need updating to match your dashboard UIDs:

1. Open the **Pod Detail Dashboard** — copy the UID from the URL: `/d/YOUR_POD_UID/...`
2. Open the **Node Detail Dashboard** — copy the UID from the URL: `/d/YOUR_NODE_UID/...`
3. On the **Cluster Heatmap**, edit each pod panel → Data Links → replace the existing UID with your Pod Detail UID
4. Edit each node panel → Data Links → replace the existing UID with your Node Detail UID

Data link format for pods:
```
/d/YOUR_POD_UID/?var-datasource=${datasource}&var-pod=${__field.labels.pod}&var-namespace=${__field.labels.namespace}
```

Data link format for nodes:
```
/d/YOUR_NODE_UID/?var-datasource=${datasource}&var-node=${__field.labels.node}&var-resolution=1m
```

### Step 3 — Customise Node Name Regex (If Needed)

The heatmap uses `label_replace` to shorten node names for display. The default regex strips a `generic-` prefix and random suffixes:

```
^generic-(.+)-[a-z0-9]+-([a-z0-9]+)$
```

If your nodes follow a different naming pattern, update the regex in node panel queries or remove the `label_replace` wrapper entirely to show full node names.

### Step 4 — Adjust Thresholds

Default thresholds are calibrated for general use:

| Panel | Green | Orange | Red |
|-------|-------|--------|-----|
| Node CPU Usage % | 0-70% | 70-90% | 90%+ |
| Node Memory Usage % | 0-70% | 70-90% | 90%+ |
| Pod CPU (% of Limit) | 0-70% | 70-90% | 90%+ |
| Pod Memory (% of Limit) | 0-70% | 70-90% | 90%+ |
| Pod Restarts (1h) | 0 | 1-4 | 5+ |
| Disk/Memory Pressure | 0 (healthy) | — | 1 (pressure detected) |
| Nodes Not Ready | 0 | 1-2 | 3+ |

### Step 5 — Variable Data Source Configuration

Variables must hardcode the Prometheus datasource directly — never use `$datasource` in a variable definition. Only panels can reference `${datasource}`. This is a Grafana limitation that causes parse errors if not followed.

## Key PromQL Patterns

**Percentage-based pod metrics (usage ÷ limits × 100):**
```promql
(
  sum by (pod, namespace) (
    rate(container_cpu_usage_seconds_total{container!="", namespace=~"$namespace"}[5m])
  )
  /
  sum by (pod, namespace) (
    kube_pod_container_resource_limits{resource="cpu", namespace=~"$namespace"}
  )
) * 100
```

**Cross-metric node joins (cAdvisor → kube_pod_info → node label):**
```promql
(
  sum by (node) (
    rate(container_cpu_usage_seconds_total{container!=""}[5m])
    * on(namespace, pod) group_left(node) kube_pod_info
  )
  /
  sum by (node) (
    label_replace(machine_cpu_cores, "node", "$1", "kubernetes_io_hostname", "(.*)")
  )
) * 100
```

**Filtered pod status (show only one phase):**
```promql
kube_pod_status_phase{phase="Running", namespace=~"$namespace"} == 1
```

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Panels show "No data" | Datasource not selected or variable not resolving | Select Prometheus from dropdown; check variable queries |
| All boxes are red | Thresholds too low | Adjust thresholds in panel settings |
| Node names show "Value" | Label mismatch | Check if metric uses `node`, `instance`, or `kubernetes_io_hostname` |
| Drill-down opens with no data | Dashboard UID mismatch or datasource not passed | Update data link URLs with correct UIDs and `var-datasource` |
| Pods without limits don't appear | No resource limits set on those pods | Expected — pods without limits can't show % usage |
| Two shades of green | Color mode set to "Background" | Change to "Background Solid" in Stat styles |
| Completed pods show red | Using `kube_pod_status_ready` instead of `kube_pod_status_phase` | Use separate panels per phase with `== 1` filter |
| Variables cause parse errors | Variable referencing `$datasource` as its own datasource | Hardcode Prometheus directly in variable settings |
| `count()` returns wrong node count | Counts series not values | Use `sum()` instead — adds actual 0/1 values |

## Customisation Notes

- The `kubernetes_io_hostname` label in node CPU queries may vary by cluster — some use `node` directly
- The `container!=""` filter excludes pod-level summary containers that inflate metrics
- Network and disk panels on the Pod Detail dashboard have arbitrary thresholds — adjust based on your workload patterns
- All dashboards support multiple Prometheus datasources via the datasource dropdown variable
- Tested with Grafana 12.x and Prometheus-based monitoring stacks (kube-prometheus-stack)

## License

MIT — use freely, modify as needed, attribution appreciated.

## Author

Built from scratch for real-world Kubernetes cluster monitoring. Every query tested against a production environment. Contributions and feedback welcome.
