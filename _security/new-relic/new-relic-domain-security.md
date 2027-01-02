---
api_specs:
- filename: new-relic-alerts-api-openapi.yml
  format: yaml
  label: New Relic Alerts API
  slug: new-relic-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-alerts-api-openapi.yml
- filename: new-relic-applications-api-openapi.yml
  format: yaml
  label: New Relic Applications API
  slug: new-relic-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-applications-api-openapi.yml
- filename: new-relic-events-api-openapi.yml
  format: yaml
  label: New Relic Events API
  slug: new-relic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-events-api-openapi.yml
- filename: new-relic-get-api-openapi.yml
  format: yaml
  label: New Relic Get API
  slug: new-relic-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-get-api-openapi.yml
- filename: new-relic-logs-api-openapi.yml
  format: yaml
  label: New Relic Logs API
  slug: new-relic-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-logs-api-openapi.yml
- filename: new-relic-metrics-api-openapi.yml
  format: yaml
  label: New Relic Metrics API
  slug: new-relic-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-metrics-api-openapi.yml
- filename: new-relic-traces-api-openapi.yml
  format: yaml
  label: New Relic Traces API
  slug: new-relic-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/new-relic/openapi/new-relic-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: newrelic.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - zoom
hosts:
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: www.newrelic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: newrelic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 23 03:43:40 2027 GMT
  host: developer.newrelic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: New Relic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for New Relic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: New Relic
provider_slug: new-relic
slug: new-relic-domain-security
source_filename: new-relic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newrelic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: newrelic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.newrelic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 03:43:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: newrelic.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/new-relic/security/new-relic-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Analysis
- Analytics
- APM
- DevOps
- Infrastructure
- Monitoring
- Observability
- Performance
- Platform
- Real-Time
---
