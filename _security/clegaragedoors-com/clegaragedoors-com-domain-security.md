---
api_specs:
- filename: clegaragedoors-com-knowledge-api-openapi.yml
  format: yaml
  label: CLE Garage Door Repair & Installation Knowledge API
  slug: clegaragedoors-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clegaragedoors-com/openapi/clegaragedoors-com-knowledge-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: clegaragedoors.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: clegaragedoors.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  6 17:58:21 2027 GMT
  host: clegaragedoors.com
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
- cert_expires: Feb 10 00:48:28 2027 GMT
  host: mcp.clegaragedoors.com
  hsts: null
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
name: CLE Garage Door Repair & Installation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CLE Garage Door Repair & Installation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: CLE Garage Door Repair & Installation
provider_slug: clegaragedoors-com
slug: clegaragedoors-com-domain-security
source_filename: clegaragedoors-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clegaragedoors.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:58:21 2027 GMT\n  hsts: false\n- host: mcp.clegaragedoors.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:48:28 2027 GMT\n  hsts: null\ndomains:\n- domain: clegaragedoors.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: clegaragedoors.com\n      alpn:\n      - h2\n    \
  \  - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/clegaragedoors-com/security/clegaragedoors-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Garage Doors
- Home Services
- Repair
- Installations
- Local Business
- Cleveland
---
