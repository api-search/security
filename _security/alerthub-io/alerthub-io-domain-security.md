---
api_specs:
- filename: alerthub-io-event-api-openapi.yml
  format: yaml
  label: AlertHub Event API
  slug: alerthub-io-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-event-api-openapi.yml
- filename: alerthub-io-profiles-api-openapi.yml
  format: yaml
  label: AlertHub Profiles API
  slug: alerthub-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-profiles-api-openapi.yml
- filename: alerthub-io-schedule-api-openapi.yml
  format: yaml
  label: AlertHub Schedule API
  slug: alerthub-io-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-schedule-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alerthub.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 27 19:57:10 2027 GMT
  host: alerthub.io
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
name: AlertHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlertHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AlertHub
provider_slug: alerthub-io
slug: alerthub-io-domain-security
source_filename: alerthub-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alerthub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:57:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alerthub.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alerthub-io/security/alerthub-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Alerting
- Notification
- DevOps
- Monitoring
- Webhook
- MCP
- Scheduling
---
