---
api_specs:
- filename: kestrelvoice-com-openapi-generated.yml
  format: yaml
  label: KestrelVoice API
  slug: kestrelvoice-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kestrelvoice-com/openapi/_ae-authored/kestrelvoice-com-openapi-generated.yml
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
  domain: kestrelvoice.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 06:45:29 2027 GMT
  host: kestrelvoice.com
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
name: KestrelVoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KestrelVoice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: KestrelVoice
provider_slug: kestrelvoice-com
slug: kestrelvoice-com-domain-security
source_filename: kestrelvoice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kestrelvoice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:45:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kestrelvoice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kestrelvoice-com/security/kestrelvoice-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Platform
- Service Businesses
- Integration
---
