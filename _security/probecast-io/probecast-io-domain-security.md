---
api_specs:
- filename: probecast-io-catalog-api-openapi.yml
  format: yaml
  label: Probecast Catalog API
  slug: probecast-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-catalog-api-openapi.yml
- filename: probecast-io-clients-api-openapi.yml
  format: yaml
  label: Probecast Clients API
  slug: probecast-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-clients-api-openapi.yml
- filename: probecast-io-heartbeats-api-openapi.yml
  format: yaml
  label: Probecast Heartbeats API
  slug: probecast-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-heartbeats-api-openapi.yml
- filename: probecast-io-incidents-api-openapi.yml
  format: yaml
  label: Probecast Incidents API
  slug: probecast-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-incidents-api-openapi.yml
- filename: probecast-io-me-api-openapi.yml
  format: yaml
  label: Probecast Me API
  slug: probecast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-me-api-openapi.yml
- filename: probecast-io-monitors-api-openapi.yml
  format: yaml
  label: Probecast Monitors API
  slug: probecast-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-monitors-api-openapi.yml
- filename: probecast-io-signup-api-openapi.yml
  format: yaml
  label: Probecast Signup API
  slug: probecast-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-signup-api-openapi.yml
- filename: probecast-io-status-api-openapi.yml
  format: yaml
  label: Probecast Status API
  slug: probecast-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probecast-io/openapi/probecast-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: probecast.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 05:20:41 2027 GMT
  host: probecast.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Probecast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Probecast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Probecast
provider_slug: probecast-io
slug: probecast-io-domain-security
source_filename: probecast-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: probecast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:20:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: probecast.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/probecast-io/security/probecast-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Uptime Monitoring
- Status Pages
- Heartbeats
- MCP
- Incident Management
- Agencies
---
