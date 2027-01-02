---
api_specs:
- filename: rtkmotion-io-catalog-api-openapi.yml
  format: yaml
  label: RTK Motion Catalog API
  slug: rtkmotion-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-catalog-api-openapi.yml
- filename: rtkmotion-io-paid-api-openapi.yml
  format: yaml
  label: RTK Motion Paid API
  slug: rtkmotion-io-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-paid-api-openapi.yml
- filename: rtkmotion-io-well-known-api-openapi.yml
  format: yaml
  label: RTK Motion .well Known API
  slug: rtkmotion-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-well-known-api-openapi.yml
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
  domain: rtkmotion.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 11:54:23 2027 GMT
  host: rtkmotion.io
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
- cert_expires: Jan 17 16:35:06 2027 GMT
  host: api.rtkmotion.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RTK Motion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTK Motion, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RTK Motion
provider_slug: rtkmotion-io
slug: rtkmotion-io-domain-security
source_filename: rtkmotion-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rtkmotion.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:54:23 2027 GMT\n  hsts: false\n- host: api.rtkmotion.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:35:06 2027 GMT\n  hsts: false\ndomains:\n- domain: rtkmotion.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rtkmotion-io/security/rtkmotion-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Motion Capture
- Health
- Robotics
---
