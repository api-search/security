---
api_specs:
- filename: assurant-claims-api-openapi.yml
  format: yaml
  label: Assurant Claims API
  slug: assurant-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assurant/openapi/assurant-claims-api-openapi.yml
- filename: assurant-enrollments-api-openapi.yml
  format: yaml
  label: Assurant Enrollments API
  slug: assurant-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assurant/openapi/assurant-enrollments-api-openapi.yml
- filename: assurant-policies-api-openapi.yml
  format: yaml
  label: Assurant Policies API
  slug: assurant-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assurant/openapi/assurant-policies-api-openapi.yml
- filename: assurant-products-api-openapi.yml
  format: yaml
  label: Assurant Products API
  slug: assurant-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assurant/openapi/assurant-products-api-openapi.yml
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
  domain: assurant.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: www.assurant.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: housing-apis.developer.assurant.com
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
- host: api-prod.portal.assurant.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Assurant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assurant, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Assurant
provider_slug: assurant
slug: assurant-domain-security
source_filename: assurant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.assurant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: housing-apis.developer.assurant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\n- host: api-prod.portal.assurant.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: assurant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 4\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assurant/security/assurant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Device Protection
- Embedded Insurance
- Housing
- Claims
- Fortune 500
---
