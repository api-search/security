---
api_specs:
- filename: propzapi-com-account-api-openapi.yml
  format: yaml
  label: propzapi-com Account API
  slug: propzapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propzapi-com/openapi/propzapi-com-account-api-openapi.yml
- filename: propzapi-com-billing-api-openapi.yml
  format: yaml
  label: propzapi-com Billing API
  slug: propzapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propzapi-com/openapi/propzapi-com-billing-api-openapi.yml
- filename: propzapi-com-images-api-openapi.yml
  format: yaml
  label: propzapi-com Images API
  slug: propzapi-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propzapi-com/openapi/propzapi-com-images-api-openapi.yml
- filename: propzapi-com-meta-api-openapi.yml
  format: yaml
  label: propzapi-com Meta API
  slug: propzapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propzapi-com/openapi/propzapi-com-meta-api-openapi.yml
- filename: propzapi-com-qr-api-openapi.yml
  format: yaml
  label: propzapi-com Qr API
  slug: propzapi-com-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propzapi-com/openapi/propzapi-com-qr-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: propzapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 13:34:38 2027 GMT
  host: propzapi.com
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
- cert_expires: Feb 27 01:54:12 2027 GMT
  host: api.propzapi.com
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
name: propzapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for propzapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: propzapi-com
provider_slug: propzapi-com
slug: propzapi-com-domain-security
source_filename: propzapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propzapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:34:38 2027 GMT\n  hsts: null\n- host: api.propzapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 01:54:12 2027 GMT\n  hsts: null\ndomains:\n- domain: propzapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propzapi-com/security/propzapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Image Generation
- Rendering
- AI Agents
---
