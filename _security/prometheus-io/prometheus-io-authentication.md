---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prometheus-io-admin-api-openapi.yml
  format: yaml
  label: Prometheus Admin API
  slug: prometheus-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-admin-api-openapi.yml
- filename: prometheus-io-alert-api-openapi.yml
  format: yaml
  label: Prometheus Alert API
  slug: prometheus-io-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-alert-api-openapi.yml
- filename: prometheus-io-alertgroup-api-openapi.yml
  format: yaml
  label: Prometheus Alertgroup API
  slug: prometheus-io-alertgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-alertgroup-api-openapi.yml
- filename: prometheus-io-alerts-api-openapi.yml
  format: yaml
  label: Prometheus Alerts API
  slug: prometheus-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-alerts-api-openapi.yml
- filename: prometheus-io-features-api-openapi.yml
  format: yaml
  label: Prometheus Features API
  slug: prometheus-io-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-features-api-openapi.yml
- filename: prometheus-io-general-api-openapi.yml
  format: yaml
  label: Prometheus General API
  slug: prometheus-io-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-general-api-openapi.yml
- filename: prometheus-io-labels-api-openapi.yml
  format: yaml
  label: Prometheus Labels API
  slug: prometheus-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-labels-api-openapi.yml
- filename: prometheus-io-metadata-api-openapi.yml
  format: yaml
  label: Prometheus Metadata API
  slug: prometheus-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-metadata-api-openapi.yml
- filename: prometheus-io-notifications-api-openapi.yml
  format: yaml
  label: Prometheus Notifications API
  slug: prometheus-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-notifications-api-openapi.yml
- filename: prometheus-io-otlp-api-openapi.yml
  format: yaml
  label: Prometheus Otlp API
  slug: prometheus-io-otlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-otlp-api-openapi.yml
- filename: prometheus-io-query-api-openapi.yml
  format: yaml
  label: Prometheus Query API
  slug: prometheus-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-query-api-openapi.yml
- filename: prometheus-io-receiver-api-openapi.yml
  format: yaml
  label: Prometheus Receiver API
  slug: prometheus-io-receiver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-receiver-api-openapi.yml
- filename: prometheus-io-remote-api-openapi.yml
  format: yaml
  label: Prometheus Remote API
  slug: prometheus-io-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-remote-api-openapi.yml
- filename: prometheus-io-rules-api-openapi.yml
  format: yaml
  label: Prometheus Rules API
  slug: prometheus-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-rules-api-openapi.yml
- filename: prometheus-io-series-api-openapi.yml
  format: yaml
  label: Prometheus Series API
  slug: prometheus-io-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-series-api-openapi.yml
- filename: prometheus-io-silence-api-openapi.yml
  format: yaml
  label: Prometheus Silence API
  slug: prometheus-io-silence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-silence-api-openapi.yml
- filename: prometheus-io-status-api-openapi.yml
  format: yaml
  label: Prometheus Status API
  slug: prometheus-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-status-api-openapi.yml
- filename: prometheus-io-targets-api-openapi.yml
  format: yaml
  label: Prometheus Targets API
  slug: prometheus-io-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometheus-io/openapi/prometheus-io-targets-api-openapi.yml
auth_types: []
description: Authentication methods supported by Prometheus and Alertmanager as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Prometheus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prometheus declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Prometheus
provider_slug: prometheus-io
scheme_count: 2
schemes:
- evidence: Prometheus supports basic authentication and TLS.
  header: Authorization
  how_to_obtain: Usernames and hashed passwords are defined in the configuration under `basic_auth_users`.
  location: header
  name: basic_auth
  type: http-basic
- evidence: Prometheus supports basic authentication and TLS.
  how_to_obtain: TLS certificates are configured via `tls_server_config` and `client_auth_type` settings.
  location: tls
  name: client_certificate
  type: mtls
slug: prometheus-io-authentication
source_filename: prometheus-io-authentication.yml
source_heading: Authentication Profile
source_url: https://prometheus.io/docs/prometheus/latest/configuration/https/
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prometheus.io/docs/prometheus/latest/configuration/https/\nsources:\n- https://prometheus.io/docs/prometheus/latest/configuration/https/\n- https://prometheus.io/docs/alerting/latest/https/\n- https://docs.docker.com/security/authentication/oidc-connections/create-manage/\n- https://docs.docker.com/security/authentication/2fa/manage/\ndescription: Authentication methods supported by Prometheus and Alertmanager as documented.\nschemes:\n- type: http-basic\n  name: basic_auth\n  evidence: Prometheus supports basic authentication and TLS.\n  location: header\n  header: Authorization\n  how_to_obtain: Usernames and hashed passwords are defined in the configuration under `basic_auth_users`.\n- type: mtls\n  name: client_certificate\n  evidence: Prometheus supports basic authentication and TLS.\n  location: tls\n  how_to_obtain: TLS certificates are configured via `tls_server_config`\
  \ and `client_auth_type` settings.\ndocs: https://prometheus.io/docs/prometheus/latest/configuration/https/\n"
source_yaml_url: https://artifacts.apis.io/prometheus-io/authentication/prometheus-io-authentication.yml
summary_line: 2 schemes
tags:
- Prometheus
- Monitoring
- Metrics
- Observability
- Time Series
- Alerting
- Cloud-Native
- CNCF
- Open Source
- PromQL
- Telemetry
---
