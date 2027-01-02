---
api_specs:
- filename: verisk-catastrophe-api-openapi.yml
  format: yaml
  label: Verisk Catastrophe API
  slug: verisk-catastrophe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisk/openapi/verisk-catastrophe-api-openapi.yml
- filename: verisk-claims-api-openapi.yml
  format: yaml
  label: Verisk Claims API
  slug: verisk-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisk/openapi/verisk-claims-api-openapi.yml
- filename: verisk-property-api-openapi.yml
  format: yaml
  label: Verisk Property API
  slug: verisk-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisk/openapi/verisk-property-api-openapi.yml
- filename: verisk-risk-scoring-api-openapi.yml
  format: yaml
  label: Verisk Risk Scoring API
  slug: verisk-risk-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisk/openapi/verisk-risk-scoring-api-openapi.yml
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
  domain: verisk.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Jan 27 14:38:31 2027 GMT
  host: www.verisk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: gateway-documentation.verisk.com
  hsts: false
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: gateway.verisk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Verisk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verisk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verisk
provider_slug: verisk
slug: verisk-domain-security
source_filename: verisk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verisk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:38:31 2027 GMT\n  hsts: false\n- host: gateway-documentation.verisk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: gateway.verisk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verisk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n\
  \  - miro\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verisk/security/verisk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Analytics
- Risk Management
- Property Data
- Catastrophe Modeling
- Underwriting
- Claims
---
