---
api_specs:
- filename: vividcortex-alerts-api-openapi.yml
  format: yaml
  label: VividCortex Alerts API
  slug: vividcortex-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vividcortex/openapi/vividcortex-alerts-api-openapi.yml
- filename: vividcortex-events-api-openapi.yml
  format: yaml
  label: VividCortex Events API
  slug: vividcortex-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vividcortex/openapi/vividcortex-events-api-openapi.yml
- filename: vividcortex-hosts-api-openapi.yml
  format: yaml
  label: VividCortex Hosts API
  slug: vividcortex-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vividcortex/openapi/vividcortex-hosts-api-openapi.yml
- filename: vividcortex-metrics-api-openapi.yml
  format: yaml
  label: VividCortex Metrics API
  slug: vividcortex-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vividcortex/openapi/vividcortex-metrics-api-openapi.yml
- filename: vividcortex-queries-api-openapi.yml
  format: yaml
  label: VividCortex Queries API
  slug: vividcortex-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vividcortex/openapi/vividcortex-queries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vividcortex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 22:20:15 2027 GMT
  host: vividcortex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: docs.vividcortex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: app.vividcortex.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VividCortex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VividCortex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VividCortex
provider_slug: vividcortex
slug: vividcortex-domain-security
source_filename: vividcortex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vividcortex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:20:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vividcortex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.vividcortex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: vividcortex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/vividcortex/security/vividcortex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Database
- Performance Monitoring
- Observability
- Monitoring
- APM
- Database Performance
- SQL
- DevOps
- SolarWinds
---
