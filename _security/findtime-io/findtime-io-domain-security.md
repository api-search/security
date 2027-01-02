---
api_specs:
- filename: findtime-io-time-intelligence-api-openapi-generated.yml
  format: yaml
  label: findtime.io Time Intelligence API
  slug: time-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-time-intelligence-api-openapi-generated.yml
- filename: findtime-io-booking-api-openapi-generated.yml
  format: yaml
  label: findtime.io Booking API
  slug: booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-booking-api-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: findtime.io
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
- cert_expires: Feb  7 18:13:12 2027 GMT
  host: findtime.io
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
name: findtime.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for findtime.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: findtime.io
provider_slug: findtime-io
slug: findtime-io-domain-security
source_filename: findtime-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: findtime.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: findtime.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findtime-io/security/findtime-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Timezone
- Scheduling
- Meeting Planning
- Calendar
- MCP
- Booking
- Date & Time
---
