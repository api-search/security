---
api_specs:
- filename: tryisomor-com-capabilities-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Capabilities API
  slug: tryisomor-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-capabilities-api-openapi.yml
- filename: tryisomor-com-files-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Files API
  slug: tryisomor-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-files-api-openapi.yml
- filename: tryisomor-com-quota-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Quota API
  slug: tryisomor-com-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-quota-api-openapi.yml
- filename: tryisomor-com-translations-api-openapi.yml
  format: yaml
  label: Edmunds Studio Limited Translations API
  slug: tryisomor-com-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryisomor-com/openapi/tryisomor-com-translations-api-openapi.yml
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
  domain: tryisomor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 16:48:56 2027 GMT
  host: tryisomor.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Edmunds Studio Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edmunds Studio Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Edmunds Studio Limited
provider_slug: tryisomor-com
slug: tryisomor-com-domain-security
source_filename: tryisomor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryisomor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:48:56 2027 GMT\n  hsts: null\ndomains:\n- domain: tryisomor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryisomor-com/security/tryisomor-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PDF Translation
- Layout preservation
- Document Translation
- Bilingual PDFs
- Research Tools
- Technical manuals
---
