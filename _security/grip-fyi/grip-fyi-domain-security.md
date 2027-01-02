---
api_specs:
- filename: grip-fyi-compare-api-openapi.yml
  format: yaml
  label: GRIP Compare API
  slug: grip-fyi-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grip-fyi/openapi/grip-fyi-compare-api-openapi.yml
- filename: grip-fyi-embed-api-openapi.yml
  format: yaml
  label: GRIP Embed API
  slug: grip-fyi-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grip-fyi/openapi/grip-fyi-embed-api-openapi.yml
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
  domain: grip.fyi
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 19:59:44 2027 GMT
  host: grip.fyi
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
- cert_expires: Feb 27 19:59:44 2027 GMT
  host: api.grip.fyi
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
name: GRIP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GRIP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: GRIP
provider_slug: grip-fyi
slug: grip-fyi-domain-security
source_filename: grip-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grip.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:59:44 2027 GMT\n  hsts: false\n- host: api.grip.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:59:44 2027 GMT\n  hsts: false\ndomains:\n- domain: grip.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grip-fyi/security/grip-fyi-domain-security.yml
summary_line: TLSv1.3
tags:
- Discovery
- Invocation
- Capabilities
- Machine
- Blockchain
- Robotics
---
