---
api_specs:
- filename: steadywrk-app-agentic-commerce-api-openapi.yml
  format: yaml
  label: STEADYWRK Agentic Commerce API
  slug: steadywrk-app-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-agentic-commerce-api-openapi.yml
- filename: steadywrk-app-dispatch-public-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Public API
  slug: steadywrk-app-dispatch-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-public-api-openapi.yml
- filename: steadywrk-app-dispatch-write-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Write API
  slug: steadywrk-app-dispatch-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-write-api-openapi.yml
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
  domain: steadywrk.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 03:08:24 2027 GMT
  host: steadywrk.app
  hsts: true
  hsts_max_age: 63072000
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
name: STEADYWRK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for STEADYWRK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: STEADYWRK
provider_slug: steadywrk-app
slug: steadywrk-app-domain-security
source_filename: steadywrk-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: steadywrk.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:08:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: steadywrk.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steadywrk-app/security/steadywrk-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Superintelligence
- Field Work
- Learning
---
