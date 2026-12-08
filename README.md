# Ultimate DevOps Monitoring Project

A hands-on monitoring stack for a Java web application running on an AWS EC2 VM. Prometheus collects host and application reachability metrics, Blackbox Exporter probes HTTP endpoints, and Alertmanager routes firing alerts to email.

The setup is split across two Linux VMs: one runs the sample Boardgame application and Node Exporter; the other runs Prometheus, Blackbox Exporter, and Alertmanager. The screenshots below document healthy scrape targets, configured alert rules, Blackbox probes, and delivered alerts.

## Architecture

```text
Boardgame app VM
  ├── Boardgame Java application (port 8080)
  └── Node Exporter (port 9100)
             │ scraped by
             ▼
Monitoring VM
  ├── Prometheus (port 9090)
  ├── Blackbox Exporter (port 9115) ── probes HTTP endpoints
  └── Alertmanager (port 9093) ── sends email notifications
```

Prometheus evaluates alert rules and sends firing alerts to Alertmanager. The configured rules cover unavailable targets, failed website probes, and host resource conditions such as memory, disk, and CPU.

## Components

| Component | Purpose | Port |
|---|---|---:|
| [Prometheus](https://prometheus.io/) | Scrapes metrics and evaluates alert rules | 9090 |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Exposes Linux host metrics | 9100 |
| [Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) | Probes configured HTTP/HTTPS endpoints | 9115 |
| [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Groups and routes Prometheus alerts to email | 9093 |
| [Boardgame sample app](https://github.com/jaiswaladi246/Boardgame) | Java app used as a monitored endpoint | 8080 |

## Setup walkthrough

### 1. Prepare two VMs

Create two Linux VMs (the original walkthrough uses EC2):

- **Application VM:** Boardgame app and Node Exporter.
- **Monitoring VM:** Prometheus, Blackbox Exporter, and Alertmanager.

Install `wget` and `tar`, update packages on both machines, and configure firewall/security-group access. Allow monitoring ports only from trusted addresses. Prometheus needs access to Node Exporter on `9100` and Blackbox Exporter on `9115`; the application endpoint must be reachable by the Blackbox probe. Keep dashboard and Alertmanager ports private unless there is a specific need to expose them.

### 2. Start the application and Node Exporter

Clone and build the [Boardgame repository](https://github.com/jaiswaladi246/Boardgame) on the application VM. Install Java 17 and Maven, run `mvn package`, then launch the generated application JAR from the `target` directory. The exact JAR name depends on the repository build output.

Download and extract the Linux AMD64 Node Exporter release on the same VM, then run it from its extracted directory:

```bash
./node_exporter
```

It exposes host metrics on port `9100`.

### 3. Install Prometheus and configure scrape targets

Download and extract Prometheus on the monitoring VM. Configure `prometheus.yml` with:

- a Prometheus self-scrape target (`localhost:9090`),
- the application VM's private or otherwise reachable address on port `9100`,
- the Blackbox scrape job and the website/app URLs to probe,
- an Alertmanager target on port `9093`, and
- the `alert_rules.yml` rule file.

Replace all example IP addresses and URLs with values for your own environment. Validate YAML indentation before starting Prometheus. Start it with:

```bash
./prometheus --config.file=prometheus.yml
```

Open the Prometheus Targets page and confirm the Prometheus, `node_exporter`, and `blackbox` targets report healthy status.

### 4. Configure Blackbox Exporter

Download and extract Blackbox Exporter on the monitoring VM. Configure its `blackbox.yml` with an HTTP probe module (for example, `http_2xx`) and start it:

```bash
./blackbox_exporter --config.file=blackbox.yml
```

In Prometheus, use the `/probe` metrics path, pass the selected probe module, and relabel each configured URL as the probe target. Set the final relabeled address to the Blackbox Exporter host and port (`9115`). Check the Blackbox Exporter page and Prometheus targets to confirm probes are succeeding.

### 5. Add alert rules and Alertmanager

Create `alert_rules.yml` with rules for unavailable instances, failed website probes, and host resource thresholds. Reference it under `rule_files` in `prometheus.yml`, and configure Prometheus to send notifications to Alertmanager at port `9093`.

Download and extract Alertmanager, then configure its route and receiver in `alertmanager.yml`. For email delivery, set your SMTP host, sender, recipient, username, and password using your own mail provider's settings. Keep credentials out of source control; use environment-specific secret handling and never commit real SMTP passwords or app credentials.

Start Alertmanager and restart or reload Prometheus after configuration changes. Verify alerts in Prometheus and Alertmanager, then test email delivery by making a monitored target unavailable or probing an unreachable URL.

## Screenshot gallery

### Prometheus targets are healthy

![Prometheus targets showing the blackbox, node_exporter, and Prometheus jobs as healthy](prometheus-targets-healthy.png)

### Configured alert rules

![Prometheus alert rules page](prometheus-alert-rules.png)

### Blackbox probe results

![Blackbox Exporter recent probe results](blackbox-exporter-probes.png)

### Alertmanager receives an instance alert

![Alertmanager showing a firing InstanceDown alert](alertmanager-instance-down.png)

### Email notification: instance down

![Email notification for an InstanceDown alert](email-alert-instance-down.png)

### Email notification: website down

![Email notification for a WebsiteDown alert](email-alert-website-down.png)

## Follow-up work

The project notes identify Grafana and Loki as the next additions. They are not represented in the screenshots included here, so this README focuses on the Prometheus, exporter, and Alertmanager setup shown.