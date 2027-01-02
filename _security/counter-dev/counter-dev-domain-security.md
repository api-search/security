---
api_specs:
- filename: counter-dev-account-api-openapi.yml
  format: yaml
  label: Counter Account API
  slug: counter-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counter-dev/openapi/counter-dev-account-api-openapi.yml
- filename: counter-dev-stats-api-openapi.yml
  format: yaml
  label: Counter Stats API
  slug: counter-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counter-dev/openapi/counter-dev-stats-api-openapi.yml
- filename: counter-dev-tracking-api-openapi.yml
  format: yaml
  label: Counter Tracking API
  slug: counter-dev-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counter-dev/openapi/counter-dev-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: counter.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
hosts:
- cert_expires: Feb 20 18:33:36 2027 GMT
  host: counter.dev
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
- cert_expires: Feb 20 18:33:36 2027 GMT
  host: t.counter.dev
  hsts: null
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
name: Counter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Counter, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Counter
provider_slug: counter-dev
slug: counter-dev-domain-security
source_filename: counter-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: counter.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:33:36 2027 GMT\n  hsts: false\n- host: t.counter.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:33:36 2027 GMT\n  hsts: null\ndomains:\n- domain: counter.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/counter-dev/security/counter-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Analytics
- Privacy
- Open Source
- Tracking
- Self-Hosted
---
