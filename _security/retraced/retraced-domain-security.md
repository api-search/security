---
api_specs:
- filename: retraced-certificates-api-openapi.yml
  format: yaml
  label: Retraced Certificates API
  slug: retraced-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-certificates-api-openapi.yml
- filename: retraced-companies-api-openapi.yml
  format: yaml
  label: Retraced Companies API
  slug: retraced-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-companies-api-openapi.yml
- filename: retraced-files-api-openapi.yml
  format: yaml
  label: Retraced Files API
  slug: retraced-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-files-api-openapi.yml
- filename: retraced-guides-api-openapi.yml
  format: yaml
  label: Retraced Guides API
  slug: retraced-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-guides-api-openapi.yml
- filename: retraced-order-hub-attachment-templates-api-openapi.yml
  format: yaml
  label: Retraced Order Hub / Attachment Templates API
  slug: retraced-order-hub-attachment-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-order-hub-attachment-templates-api-openapi.yml
- filename: retraced-order-hub-order-lines-api-openapi.yml
  format: yaml
  label: Retraced Order Hub / Order Lines API
  slug: retraced-order-hub-order-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-order-hub-order-lines-api-openapi.yml
- filename: retraced-order-hub-orders-api-openapi.yml
  format: yaml
  label: Retraced Order Hub / Orders API
  slug: retraced-order-hub-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-order-hub-orders-api-openapi.yml
- filename: retraced-product-bom-headers-api-openapi.yml
  format: yaml
  label: Retraced Product / BOM Headers API
  slug: retraced-product-bom-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-bom-headers-api-openapi.yml
- filename: retraced-product-bom-lines-api-openapi.yml
  format: yaml
  label: Retraced Product / BOM Lines API
  slug: retraced-product-bom-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-bom-lines-api-openapi.yml
- filename: retraced-product-bom-placements-api-openapi.yml
  format: yaml
  label: Retraced Product / BOM Placements API
  slug: retraced-product-bom-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-bom-placements-api-openapi.yml
- filename: retraced-product-material-headers-api-openapi.yml
  format: yaml
  label: Retraced Product / Material Headers API
  slug: retraced-product-material-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-material-headers-api-openapi.yml
- filename: retraced-product-material-lines-api-openapi.yml
  format: yaml
  label: Retraced Product / Material Lines API
  slug: retraced-product-material-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-material-lines-api-openapi.yml
- filename: retraced-product-style-properties-api-openapi.yml
  format: yaml
  label: Retraced Product / Style Properties API
  slug: retraced-product-style-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-style-properties-api-openapi.yml
- filename: retraced-product-style-types-api-openapi.yml
  format: yaml
  label: Retraced Product / Style Types API
  slug: retraced-product-style-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-style-types-api-openapi.yml
- filename: retraced-product-styles-api-openapi.yml
  format: yaml
  label: Retraced Product / Styles API
  slug: retraced-product-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-styles-api-openapi.yml
- filename: retraced-product-supply-chains-api-openapi.yml
  format: yaml
  label: Retraced Product / Supply Chains API
  slug: retraced-product-supply-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-product-supply-chains-api-openapi.yml
- filename: retraced-release-notes-api-openapi.yml
  format: yaml
  label: Retraced Release Notes API
  slug: retraced-release-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retraced/openapi/retraced-release-notes-api-openapi.yml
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
  domain: retraced.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
hosts:
- cert_expires: Jan 28 14:27:25 2027 GMT
  host: www.retraced.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Feb  5 03:38:43 2027 GMT
  host: publicapi.retraced.com
  hsts: true
  hsts_max_age: 0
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Retraced Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Retraced, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Retraced
provider_slug: retraced
slug: retraced-domain-security
source_filename: retraced-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.retraced.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:27:25 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: publicapi.retraced.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:38:43 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: retraced.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/retraced/security/retraced-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Applicative Saas
- Supply Chain
- Sustainability
- Compliance
- Fashion
- Traceability
- Digital Product Passport
- ESG
---
