---
api_specs:
- filename: flitch-io-audit-api-openapi.yml
  format: yaml
  label: Flitch Audit API
  slug: flitch-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-audit-api-openapi.yml
- filename: flitch-io-calculations-api-openapi.yml
  format: yaml
  label: Flitch Calculations API
  slug: flitch-io-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-calculations-api-openapi.yml
- filename: flitch-io-changes-api-openapi.yml
  format: yaml
  label: Flitch Changes API
  slug: flitch-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-changes-api-openapi.yml
- filename: flitch-io-connections-api-openapi.yml
  format: yaml
  label: Flitch Connections API
  slug: flitch-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-connections-api-openapi.yml
- filename: flitch-io-dashboards-api-openapi.yml
  format: yaml
  label: Flitch Dashboards API
  slug: flitch-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-dashboards-api-openapi.yml
- filename: flitch-io-datasets-api-openapi.yml
  format: yaml
  label: Flitch Datasets API
  slug: flitch-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-datasets-api-openapi.yml
- filename: flitch-io-me-api-openapi.yml
  format: yaml
  label: Flitch Me API
  slug: flitch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-me-api-openapi.yml
- filename: flitch-io-space-api-openapi.yml
  format: yaml
  label: Flitch Space API
  slug: flitch-io-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-space-api-openapi.yml
- filename: flitch-io-tables-api-openapi.yml
  format: yaml
  label: Flitch Tables API
  slug: flitch-io-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flitch-io/openapi/flitch-io-tables-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flitch.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 22 13:08:12 2027 GMT
  host: flitch.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flitch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flitch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flitch
provider_slug: flitch-io
slug: flitch-io-domain-security
source_filename: flitch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flitch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:08:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flitch.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flitch-io/security/flitch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Business Intelligence
- Dashboards
- Analytics
- Artificial Intelligence
- App Builder
- Workflows
- MCP
- Data Integration
---
