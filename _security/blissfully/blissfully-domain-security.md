---
api_specs:
- filename: blissfully-pricing-api-openapi.yml
  format: yaml
  label: Blissfully Pricing API
  slug: blissfully-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blissfully/openapi/blissfully-pricing-api-openapi.yml
- filename: blissfully-products-api-openapi.yml
  format: yaml
  label: Blissfully Products API
  slug: blissfully-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blissfully/openapi/blissfully-products-api-openapi.yml
- filename: blissfully-vendors-api-openapi.yml
  format: yaml
  label: Blissfully Vendors API
  slug: blissfully-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blissfully/openapi/blissfully-vendors-api-openapi.yml
- filename: blissfully-webhooks-api-openapi.yml
  format: yaml
  label: Blissfully Webhooks API
  slug: blissfully-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blissfully/openapi/blissfully-webhooks-api-openapi.yml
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
  dnssec_validated: false
  domain: vendr.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.vendr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:06:08 2027 GMT
  host: developers.vendr.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:46:34 2027 GMT
  host: api.vendr.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blissfully Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blissfully, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blissfully
provider_slug: blissfully
slug: blissfully-domain-security
source_filename: blissfully-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vendr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.vendr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:06:08 2027 GMT\n  hsts: false\n- host: api.vendr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:46:34 2027 GMT\n  hsts: null\ndomains:\n- domain: vendr.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n\
  \  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blissfully/security/blissfully-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Procurement
- SaaS Discovery
- SaaS Management
- Software Procurement
- Spend Optimization
- Vendor Management
---
