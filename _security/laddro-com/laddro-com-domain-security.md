---
api_specs:
- filename: laddro-com-cover-letters-api-openapi.yml
  format: yaml
  label: Laddro Cover Letters API
  slug: laddro-com-cover-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laddro-com/openapi/laddro-com-cover-letters-api-openapi.yml
- filename: laddro-com-export-api-openapi.yml
  format: yaml
  label: Laddro Export API
  slug: laddro-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laddro-com/openapi/laddro-com-export-api-openapi.yml
- filename: laddro-com-resumes-api-openapi.yml
  format: yaml
  label: Laddro Resumes API
  slug: laddro-com-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laddro-com/openapi/laddro-com-resumes-api-openapi.yml
- filename: laddro-com-tailor-api-openapi.yml
  format: yaml
  label: Laddro Tailor API
  slug: laddro-com-tailor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laddro-com/openapi/laddro-com-tailor-api-openapi.yml
- filename: laddro-com-templates-api-openapi.yml
  format: yaml
  label: Laddro Templates API
  slug: laddro-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laddro-com/openapi/laddro-com-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: laddro.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 28 18:46:23 2027 GMT
  host: laddro.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 17:12:43 2027 GMT
  host: docs.laddro.com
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
- cert_expires: Jan 22 12:35:03 2027 GMT
  host: api.laddro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Laddro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laddro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Laddro
provider_slug: laddro-com
slug: laddro-com-domain-security
source_filename: laddro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: laddro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:46:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.laddro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 17:12:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.laddro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:35:03 2027 GMT\n  hsts: null\ndomains:\n- domain: laddro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laddro-com/security/laddro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Resume Builder
- Career Toolkit
- Artificial Intelligence
- GDPR
- Free
- Paid Plans
---
