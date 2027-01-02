---
api_specs:
- filename: lazyads-ai-openapi-generated.yml
  format: yaml
  label: Lazy Ads API
  slug: lazyads-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyads-ai/openapi/_ae-authored/lazyads-ai-openapi-generated.yml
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
  domain: lazyads.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  3 10:53:07 2027 GMT
  host: lazyads.ai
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
name: Lazy Ads Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lazy Ads, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Lazy Ads
provider_slug: lazyads-ai
slug: lazyads-ai-domain-security
source_filename: lazyads-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lazyads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:53:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lazyads.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lazyads-ai/security/lazyads-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
---
