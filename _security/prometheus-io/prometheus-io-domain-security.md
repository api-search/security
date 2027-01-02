---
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
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prometheus.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 17:09:46 2027 GMT
  host: www.prometheus.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 17:09:46 2027 GMT
  host: prometheus.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Prometheus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prometheus, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Prometheus
provider_slug: prometheus-io
slug: prometheus-io-domain-security
source_filename: prometheus-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prometheus.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:09:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: prometheus.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:09:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: prometheus.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: false\n  txt_verifications:\n\
  \  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prometheus-io/security/prometheus-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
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
