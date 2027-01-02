---
api_specs:
- filename: deeprecall-io-health-api-openapi.yml
  format: yaml
  label: DeepRecall Health API
  slug: deeprecall-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeprecall-io/openapi/deeprecall-io-health-api-openapi.yml
- filename: deeprecall-io-recalls-api-openapi.yml
  format: yaml
  label: DeepRecall Recalls API
  slug: deeprecall-io-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeprecall-io/openapi/deeprecall-io-recalls-api-openapi.yml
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
  domain: deeprecall.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 15:59:55 2027 GMT
  host: deeprecall.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 19:02:48 2027 GMT
  host: docs.deeprecall.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:14:04 2027 GMT
  host: api.deeprecall.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DeepRecall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeepRecall, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DeepRecall
provider_slug: deeprecall-io
slug: deeprecall-io-domain-security
source_filename: deeprecall-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deeprecall.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:59:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.deeprecall.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:02:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.deeprecall.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:14:04 2027 GMT\n  hsts: null\ndomains:\n- domain: deeprecall.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deeprecall-io/security/deeprecall-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Regulatory
- Marketplace
- Compliance
- Intelligence
---
