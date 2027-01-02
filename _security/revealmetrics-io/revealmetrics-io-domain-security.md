---
api_specs:
- filename: revealmetrics-io-openapi-generated.yml
  format: yaml
  label: Reveal Metrics API
  slug: revealmetrics-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revealmetrics-io/openapi/_ae-authored/revealmetrics-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: revealmetrics.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 12:32:57 2027 GMT
  host: revealmetrics.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reveal Metrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reveal Metrics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reveal Metrics
provider_slug: revealmetrics-io
slug: revealmetrics-io-domain-security
source_filename: revealmetrics-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revealmetrics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:32:57 2027 GMT\n  hsts: false\ndomains:\n- domain: revealmetrics.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revealmetrics-io/security/revealmetrics-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Data
- Analytics
- Marketing
- API
---
