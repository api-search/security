---
api_specs:
- filename: openstatus-check-api-openapi.yml
  format: yaml
  label: OpenStatus Check API
  slug: openstatus-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstatus/openapi/openstatus-check-api-openapi.yml
- filename: openstatus-incident-api-openapi.yml
  format: yaml
  label: OpenStatus Incident API
  slug: openstatus-incident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstatus/openapi/openstatus-incident-api-openapi.yml
- filename: openstatus-monitor-api-openapi.yml
  format: yaml
  label: OpenStatus Monitor API
  slug: openstatus-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstatus/openapi/openstatus-monitor-api-openapi.yml
- filename: openstatus-page-api-openapi.yml
  format: yaml
  label: OpenStatus Page API
  slug: openstatus-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstatus/openapi/openstatus-page-api-openapi.yml
- filename: openstatus-status-report-api-openapi.yml
  format: yaml
  label: OpenStatus Status Report API
  slug: openstatus-status-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstatus/openapi/openstatus-status-report-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openstatus.dev
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan  4 06:54:46 2027 GMT
  host: www.openstatus.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 23:42:23 2027 GMT
  host: api.openstatus.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenStatus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenStatus, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenStatus
provider_slug: openstatus
slug: openstatus-domain-security
source_filename: openstatus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openstatus.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 06:54:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.openstatus.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:42:23 2027 GMT\n  hsts: null\ndomains:\n- domain: openstatus.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openstatus/security/openstatus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Synthetic Monitoring
- Uptime
- Status Pages
- Incidents
- Open Source
- Observability
---
