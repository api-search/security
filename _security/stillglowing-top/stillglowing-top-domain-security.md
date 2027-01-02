---
api_specs:
- filename: stillglowing-top-beacon-api-openapi.yml
  format: yaml
  label: The Quiet Internet Beacon API
  slug: stillglowing-top-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillglowing-top/openapi/stillglowing-top-beacon-api-openapi.yml
- filename: stillglowing-top-health-api-openapi.yml
  format: yaml
  label: The Quiet Internet Health API
  slug: stillglowing-top-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillglowing-top/openapi/stillglowing-top-health-api-openapi.yml
- filename: stillglowing-top-traces-api-openapi.yml
  format: yaml
  label: The Quiet Internet Traces API
  slug: stillglowing-top-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillglowing-top/openapi/stillglowing-top-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stillglowing.top
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 19:04:26 2027 GMT
  host: stillglowing.top
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Quiet Internet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Quiet Internet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Quiet Internet
provider_slug: stillglowing-top
slug: stillglowing-top-domain-security
source_filename: stillglowing-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stillglowing.top\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:04:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stillglowing.top\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stillglowing-top/security/stillglowing-top-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Art
- Minimalism
- Ambient
- Community
- Digital
---
