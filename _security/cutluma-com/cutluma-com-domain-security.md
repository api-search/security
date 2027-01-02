---
api_specs:
- filename: cutluma-com-cutluma-public-api-api-openapi.yml
  format: yaml
  label: CutLuma CutLuma Public API
  slug: cutluma-com-cutluma-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cutluma-com/openapi/cutluma-com-cutluma-public-api-api-openapi.yml
- filename: cutluma-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: CutLuma Llms Full.txt API
  slug: cutluma-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cutluma-com/openapi/cutluma-com-llms-full-txt-api-openapi.yml
- filename: cutluma-com-llms-txt-api-openapi.yml
  format: yaml
  label: CutLuma Llms.txt API
  slug: cutluma-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cutluma-com/openapi/cutluma-com-llms-txt-api-openapi.yml
- filename: cutluma-com-oembed-api-openapi.yml
  format: yaml
  label: CutLuma Oembed API
  slug: cutluma-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cutluma-com/openapi/cutluma-com-oembed-api-openapi.yml
- filename: cutluma-com-public-api-openapi.yml
  format: yaml
  label: CutLuma Public API
  slug: cutluma-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cutluma-com/openapi/cutluma-com-public-api-openapi.yml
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
  domain: cutluma.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 14:49:19 2027 GMT
  host: cutluma.com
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
name: CutLuma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CutLuma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CutLuma
provider_slug: cutluma-com
slug: cutluma-com-domain-security
source_filename: cutluma-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cutluma.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 14:49:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cutluma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cutluma-com/security/cutluma-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Video Editing
- Artificial Intelligence
- Free
- Online
- Multilingual
- Company
---
