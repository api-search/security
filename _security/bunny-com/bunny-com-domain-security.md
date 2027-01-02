---
api_specs:
- filename: bunny-com-openapi-generated.yml
  format: yaml
  label: Bunny API
  slug: bunny-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-com/openapi/_ae-authored/bunny-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bunny.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - hubspot
  - stripe
hosts:
- cert_expires: Feb 11 14:33:47 2027 GMT
  host: bunny.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 20:23:41 2027 GMT
  host: docs.bunny.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: subdomain.bunny.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bunny Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bunny, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bunny
provider_slug: bunny-com
slug: bunny-com-domain-security
source_filename: bunny-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bunny.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:33:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bunny.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:23:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: subdomain.bunny.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bunny.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - hubspot\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bunny-com/security/bunny-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- CPQ
- Revenue Recognition
- SaaS Analytics
- Revenue Operations
- Stripe Integration
- AI Agents
---
