---
api_specs:
- filename: dispatchtickets-com-openapi-generated.yml
  format: yaml
  label: Dispatch Tickets API
  slug: dispatchtickets-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatchtickets-com/openapi/_ae-authored/dispatchtickets-com-openapi-generated.yml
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
  domain: dispatchtickets.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 05:07:59 2027 GMT
  host: dispatchtickets.com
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
- cert_expires: Feb  8 12:21:25 2027 GMT
  host: api.dispatchtickets.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dispatch Tickets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dispatch Tickets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dispatch Tickets
provider_slug: dispatchtickets-com
slug: dispatchtickets-com-domain-security
source_filename: dispatchtickets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dispatchtickets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 05:07:59 2027 GMT\n  hsts: false\n- host: api.dispatchtickets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:21:25 2027 GMT\n  hsts: null\ndomains:\n- domain: dispatchtickets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dispatchtickets-com/security/dispatchtickets-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Ticketing
- Help Desk
- API-First
- Software-as-a-Service
- Multi-brand
---
