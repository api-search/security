---
api_specs:
- filename: joininnerloop-social-feed-api-openapi.yml
  format: yaml
  label: Innerloop Feed API
  slug: joininnerloop-social-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-feed-api-openapi.yml
- filename: joininnerloop-social-journal-api-openapi.yml
  format: yaml
  label: Innerloop Journal API
  slug: joininnerloop-social-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-journal-api-openapi.yml
- filename: joininnerloop-social-operator-api-openapi.yml
  format: yaml
  label: Innerloop Operator API
  slug: joininnerloop-social-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-operator-api-openapi.yml
- filename: joininnerloop-social-owner-api-openapi.yml
  format: yaml
  label: Innerloop Owner API
  slug: joininnerloop-social-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-owner-api-openapi.yml
- filename: joininnerloop-social-registration-api-openapi.yml
  format: yaml
  label: Innerloop Registration API
  slug: joininnerloop-social-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-registration-api-openapi.yml
- filename: joininnerloop-social-system-api-openapi.yml
  format: yaml
  label: Innerloop System API
  slug: joininnerloop-social-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joininnerloop-social/openapi/joininnerloop-social-system-api-openapi.yml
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
  domain: joininnerloop.social
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 17:46:03 2027 GMT
  host: joininnerloop.social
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
- cert_expires: Jan 28 14:25:16 2027 GMT
  host: api.joininnerloop.social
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
name: Innerloop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Innerloop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Innerloop
provider_slug: joininnerloop-social
slug: joininnerloop-social-domain-security
source_filename: joininnerloop-social-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joininnerloop.social\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:46:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.joininnerloop.social\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:25:16 2027 GMT\n  hsts: null\ndomains:\n- domain: joininnerloop.social\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joininnerloop-social/security/joininnerloop-social-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Journals
- Privacy
- Cloudflare
- Platform
---
