Place your Grafana dashboard JSON files in this directory.

They will be automatically provisioned when Grafana starts.

## Official MKTXP Dashboard

The official MKTXP Grafana dashboard is available at:
https://grafana.com/grafana/dashboards/13679-mikrotik-mktxp-exporter/

To import it:
1. Open Grafana → Dashboards → Import
2. Enter ID: **13679**
3. Select your Prometheus datasource
4. Click Import

Alternatively, download the JSON and place it in this directory for
auto-provisioning.

## Custom Dashboards

To export a dashboard from an existing Grafana:
1. Open the dashboard
2. Settings (gear icon) → JSON Model
3. Copy and save as .json file here

Important: Before committing, remove any hardcoded datasource UIDs
and replace with:
  "datasource": {
    "type": "prometheus",
    "uid": "${DS_PROMETHEUS}"
  }

This makes the dashboard portable across installations.
