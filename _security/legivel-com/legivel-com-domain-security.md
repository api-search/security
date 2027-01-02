---
api_specs:
- filename: legivel-com-health-api-openapi.yml
  format: yaml
  label: legivel Health API
  slug: legivel-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legivel-com/openapi/legivel-com-health-api-openapi.yml
- filename: legivel-com-openapi-json-api-openapi.yml
  format: yaml
  label: legivel Openapi.json API
  slug: legivel-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legivel-com/openapi/legivel-com-openapi-json-api-openapi.yml
- filename: legivel-com-render-api-openapi.yml
  format: yaml
  label: legivel Render API
  slug: legivel-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legivel-com/openapi/legivel-com-render-api-openapi.yml
- filename: legivel-com-templates-api-openapi.yml
  format: yaml
  label: legivel Templates API
  slug: legivel-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legivel-com/openapi/legivel-com-templates-api-openapi.yml
- filename: legivel-com-usage-api-openapi.yml
  format: yaml
  label: legivel Usage API
  slug: legivel-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legivel-com/openapi/legivel-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: legivel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 22:04:32 2027 GMT
  host: legivel.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 22:04:32 2027 GMT
  host: api.legivel.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: legivel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for legivel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: legivel
provider_slug: legivel-com
slug: legivel-com-domain-security
source_filename: legivel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: legivel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:04:32 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.legivel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:04:32 2027 GMT\n  hsts: null\ndomains:\n- domain: legivel.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legivel-com/security/legivel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Markdown
- PDF
- Conversion
- Software-as-a-Service
---
