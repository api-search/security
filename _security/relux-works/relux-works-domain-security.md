---
api_specs:
- filename: relux-works-inquiries-api-openapi.yml
  format: yaml
  label: Relux Works Inquiries API
  slug: relux-works-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-inquiries-api-openapi.yml
- filename: relux-works-services-api-openapi.yml
  format: yaml
  label: Relux Works Services API
  slug: relux-works-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: relux.works
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 02:04:04 2027 GMT
  host: relux.works
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 21:31:02 2027 GMT
  host: api.relux.works
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Relux Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relux Works, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Relux Works
provider_slug: relux-works
slug: relux-works-domain-security
source_filename: relux-works-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relux.works\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:04:04 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.relux.works\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:31:02 2027 GMT\n  hsts: null\ndomains:\n- domain: relux.works\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relux-works/security/relux-works-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- MVP
- Software Development
- Vibe-Code Rescue
- Backend Services
---
