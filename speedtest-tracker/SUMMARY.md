# Table of contents

* [Introduction](README.md)
* [Features](features.md)
* [Releases Notes](releases.md)
* [Server Explorer](https://explorer.speedtest-tracker.dev/)

## 🚀 Getting Started

* [Installation](getting-started/installation/README.md)
  * [Using Docker Compose](getting-started/installation/using-docker-compose.md)
  * [Using Docker](getting-started/installation/using-docker.md)
  * [Using Kubernetes](getting-started/installation/using-kubernetes.md)
  * [Using QNAP](getting-started/installation/using-qnap.md)
  * [Using Synology](getting-started/installation/using-synology.md)
  * [Using Unraid](getting-started/installation/using-unraid.md)
* [Environment Variables](getting-started/environment-variables.md)
* [Database Drivers](getting-started/database-drivers.md)

## 🆘 Help

* [Error Messages](help/error-messages.md)
* [Frequently Asked Questions](help/faqs.md)

## 🔑 Security

* [Authentication](security/authentication.md)
* [Authorization](security/authorization.md)
* [Encryption](security/encryption.md)

## ⚙️ Settings

* [Data Integrations](settings/data-platforms/README.md)
  * [InfluxDB v2](settings/data-platforms/influxdb2.md)
  * [Prometheus](settings/data-platforms/prometheus.md)
* [Notifications](settings/notifications/README.md)
  * [Apprise](settings/notifications/apprise.md)
  * [Database](settings/notifications/database.md)
  * [Mail](settings/notifications/mail.md)
  * [Webhook](settings/notifications/webhook.md)

## 👀 Other

* [Speedtest Process](other/speedtest-process.md)
* [Proxies](other/proxies/README.md)
  * [Cloudflare Tunnel (Zero Trust)](other/proxies/cloudflare-tunnel-zero-trust.md)
  * [Traefik](other/proxies/traefik.md)
  * [Tailscale](other/proxies/tailscale.md)
  * [Nginx](other/proxies/nginx.md)
* [Commands](other/commands.md)
* [Data Dictionary](other/data-dictionary.md)
* [Embed Dashboard](other/embed-dashboard.md)
* [Health Check](other/health-check.md)
* [Community Projects](other/community-projects.md)

## 🖥️ API

* [Authorization](api/authorization.md)
* [Responses](api/responses/README.md)
  * ```yaml
    props:
      models: true
    type: builtin:openapi
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: speedtest-tracker-api
    ```
* [Deprecations](api/deprecations.md)

## <i class="fa-user-robot">:user-robot:</i> MCP Server

* [Authorization](mcp-server/authorization.md)
* [Tools](mcp-server/tools.md)

## 🤹 Contributing

* [Developing](contributing/development-environment.md)
* [Translations](contributing/translations.md)

## 🔗 More

* [Source Code](https://github.com/alexjustesen/speedtest-tracker)
* [Releases](https://github.com/alexjustesen/speedtest-tracker/releases)
* [Update the Docs](https://github.com/alexjustesen/speedtest-tracker-docs)
* [About Me](https://alexjustesen.com/?utm_campaign=oss-projects\&utm_source=speedtest-tracker-docs\&utm_medium=textlink)
* [Donate](https://github.com/sponsors/alexjustesen)
