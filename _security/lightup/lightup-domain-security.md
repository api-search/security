---
api_specs:
- filename: lightup-api-credentials-api-openapi.yml
  format: yaml
  label: Lightup API Credentials API
  slug: lightup-api-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-api-credentials-api-openapi.yml
- filename: lightup-catalogs-api-openapi.yml
  format: yaml
  label: Lightup Catalogs API
  slug: lightup-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-catalogs-api-openapi.yml
- filename: lightup-dashboard-chart-api-openapi.yml
  format: yaml
  label: Lightup Dashboard chart API
  slug: lightup-dashboard-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-dashboard-chart-api-openapi.yml
- filename: lightup-datapoints-api-openapi.yml
  format: yaml
  label: Lightup Datapoints API
  slug: lightup-datapoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-datapoints-api-openapi.yml
- filename: lightup-health-check-api-openapi.yml
  format: yaml
  label: Lightup Health check API
  slug: lightup-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-health-check-api-openapi.yml
- filename: lightup-incidents-api-openapi.yml
  format: yaml
  label: Lightup Incidents API
  slug: lightup-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-incidents-api-openapi.yml
- filename: lightup-integrations-api-openapi.yml
  format: yaml
  label: Lightup Integrations API
  slug: lightup-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-integrations-api-openapi.yml
- filename: lightup-metrics-api-openapi.yml
  format: yaml
  label: Lightup Metrics API
  slug: lightup-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-metrics-api-openapi.yml
- filename: lightup-monitors-api-openapi.yml
  format: yaml
  label: Lightup Monitors API
  slug: lightup-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-monitors-api-openapi.yml
- filename: lightup-users-api-openapi.yml
  format: yaml
  label: Lightup Users API
  slug: lightup-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-users-api-openapi.yml
- filename: lightup-workspaces-api-openapi.yml
  format: yaml
  label: Lightup Workspaces API
  slug: lightup-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-workspaces-api-openapi.yml
- filename: lightup-data-sources-api-openapi.yml
  format: yaml
  label: Lightup Data Sources API
  slug: lightup-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightup/openapi/lightup-data-sources-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lightup.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 14 05:08:33 2027 GMT
  host: www.lightup.ai
  hsts: false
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
- cert_expires: Jan 25 12:36:29 2027 GMT
  host: docs.lightup.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: app.demo.lightup.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lightup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightup, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Lightup
provider_slug: lightup
slug: lightup-domain-security
source_filename: lightup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lightup.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 05:08:33 2027 GMT\n  hsts: false\n- host: docs.lightup.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.demo.lightup.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: lightup.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightup/security/lightup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Quality
- Data Observability
- Data Monitoring
- Anomaly Detection
- Data Engineering
- Analytics
- Incident Management
- Artificial Intelligence
- Data Governance
- Company
---
