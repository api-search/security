---
api_specs:
- filename: rtblint-org-openapi-generated.yml
  format: yaml
  label: RTBlint API
  slug: rtblint-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtblint-org/openapi/_ae-authored/rtblint-org-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rtblint.org
  spf: false
hosts:
- cert_expires: Feb  2 07:10:40 2027 GMT
  host: rtblint.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RTBlint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTBlint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RTBlint
provider_slug: rtblint-org
slug: rtblint-org-domain-security
source_filename: rtblint-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rtblint.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 07:10:40 2027 GMT\n  hsts: false\ndomains:\n- domain: rtblint.org\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rtblint-org/security/rtblint-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Advertising
- OpenRTB
- Validation
- Open Source
- Rust
---
