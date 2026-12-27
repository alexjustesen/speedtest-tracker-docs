---
description: >-
  This page lists API endpoints that are deprecated and will be removed in a
  future release, with how to move to their replacements.
---

# Deprecations

## Legacy latest result endpoint

| Endpoint                    | Status                  | Replacement                  |
| --------------------------- | ----------------------- | ---------------------------- |
| `GET /api/speedtest/latest` | Deprecated, browned out | `GET /api/v1/results/latest` |

`/api/speedtest/latest` was added so dashboards built for [henrywhitaker3/Speedtest-Tracker](https://github.com/henrywhitaker3/Speedtest-Tracker) kept working after switching to Speedtest Tracker. It does not require authentication and returns details about your speedtest server to anyone who can reach the API. The v1 API replaces it and requires an API token.

### Brownout schedule

{% hint style="warning" %}
The endpoint fails for the **first 15 minutes of every hour (UTC)**, from `:00` to `:14`. Outside that window it works as before. If a dashboard widget goes blank or shows an error at the top of every hour, it is still using this endpoint.
{% endhint %}

During a brownout window the endpoint responds with `410 Gone`:

```json
{
    "message": "This endpoint is deprecated and will be removed in a future release. Use /api/v1/results/latest with an API token instead.",
    "error": "Gone",
    "documentation_url": "https://docs.speedtest-tracker.dev/api/deprecations"
}
```

Every response from the endpoint, successful or not, also includes these headers:

```http
Deprecation: @1798329600
Link: <https://docs.speedtest-tracker.dev/api/deprecations>; rel="deprecation"; type="text/html"
```

The brownout can't be turned off. The endpoint will be removed completely in a future release.

### Migrate to the v1 API

{% stepper %}
{% step %}
#### Create an API token

Create an API token on `/admin/api-tokens` with the **Read Results** ability. See [Authorization](/broken/pages/31788fef963a9737a378e3f4f7c9e4e661ed1db4).
{% endstep %}

{% step %}
#### Request the latest result

Request the latest result with the token as a bearer token:

```bash
curl -H "Accept: application/json" \
     -H "Authorization: Bearer YOUR_API_TOKEN" \
     "APP_URL/api/v1/results/latest?filter[status]=completed"
```

`filter[status]=completed` returns the last successful result. Without it you get the most recent result whatever its status, and a failed test has no download or upload values.

{% hint style="info" %}
The legacy endpoint returned download and upload in **megabits per second**. The v1 API returns `download` and `upload` in **bytes per second**, and `download_bits` and `upload_bits` in **bits per second**. To get Mbps, use `download * 8 / 1000000` or `download_bits / 1000000`.
{% endhint %}
{% endstep %}
{% endstepper %}

#### Field mapping

| Legacy field (`data.*`) | v1 field (`data.*`)                              |
| ----------------------- | ------------------------------------------------ |
| `id`                    | `id`                                             |
| `ping`                  | `ping`                                           |
| `download` (Mbps)       | `download` (bytes/s) or `download_bits` (bits/s) |
| `upload` (Mbps)         | `upload` (bytes/s) or `upload_bits` (bits/s)     |
| `server_id`             | `data.server.id`                                 |
| `server_host`           | `data.server.host`                               |
| `server_name`           | `data.server.name`                               |
| `url`                   | `data.result.url`                                |
| `scheduled`             | `scheduled`                                      |
| `failed`                | `status` (`"failed"`)                            |
| `created_at`            | `created_at`                                     |
| `updated_at`            | `updated_at`                                     |

See [Results](/broken/pages/00720e009d5a6be3548a876739350de09ddd18a1) for the full response.

### Dashboards

#### Homepage

The [Homepage](https://gethomepage.dev/widgets/services/speedtest-tracker/) speedtest widget uses the legacy endpoint unless `version: 2` is set. Switch to version 2 and add an API token with the **Read Results** ability:

```yaml
widget:
  type: speedtest
  url: http://speedtest.host.or.ip
  version: 2
  key: YOUR_API_TOKEN
```

#### Organizr

The [Organizr](https://organizr.app/) Speedtest homepage item only supports the legacy endpoint and has no setting for an API token yet. It fails during brownout windows until Organizr adds support for the v1 API.

#### Homer

The [Homer](https://github.com/homer-dashboard/homer) `SpeedtestTracker` card only supports the legacy endpoint and has no setting for an API token yet. It fails during brownout windows until Homer adds support for the v1 API.

#### Other integrations

Any script or integration that calls `/api/speedtest/latest` should follow the steps in [Migrate to the v1 API](deprecations.md#migrate-to-the-v1-api).
