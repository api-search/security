---
api_specs:
- filename: chaintraced-batch-api-openapi.yml
  format: yaml
  label: ChainTraced Batch API
  slug: chaintraced-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-batch-api-openapi.yml
- filename: chaintraced-callback-api-openapi.yml
  format: yaml
  label: ChainTraced Callback API
  slug: chaintraced-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-callback-api-openapi.yml
- filename: chaintraced-certificate-templates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificate Templates API
  slug: chaintraced-certificate-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificate-templates-api-openapi.yml
- filename: chaintraced-certificates-api-openapi.yml
  format: yaml
  label: ChainTraced Certificates API
  slug: chaintraced-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-certificates-api-openapi.yml
- filename: chaintraced-class-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Class Standard API
  slug: chaintraced-class-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-class-standard-api-openapi.yml
- filename: chaintraced-custom-characteristics-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Characteristics API
  slug: chaintraced-custom-characteristics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-characteristics-api-openapi.yml
- filename: chaintraced-custom-fields-api-openapi.yml
  format: yaml
  label: ChainTraced Custom Fields API
  slug: chaintraced-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-custom-fields-api-openapi.yml
- filename: chaintraced-manufacturing-lot-api-openapi.yml
  format: yaml
  label: ChainTraced Manufacturing Lot API
  slug: chaintraced-manufacturing-lot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-manufacturing-lot-api-openapi.yml
- filename: chaintraced-material-standard-api-openapi.yml
  format: yaml
  label: ChainTraced Material Standard API
  slug: chaintraced-material-standard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-material-standard-api-openapi.yml
- filename: chaintraced-part-approvals-api-openapi.yml
  format: yaml
  label: ChainTraced Part Approvals API
  slug: chaintraced-part-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-part-approvals-api-openapi.yml
- filename: chaintraced-product-branding-api-openapi.yml
  format: yaml
  label: ChainTraced Product Branding API
  slug: chaintraced-product-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-product-branding-api-openapi.yml
- filename: chaintraced-products-api-openapi.yml
  format: yaml
  label: ChainTraced Products API
  slug: chaintraced-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-products-api-openapi.yml
- filename: chaintraced-traceback-api-openapi.yml
  format: yaml
  label: ChainTraced Traceback API
  slug: chaintraced-traceback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaintraced/openapi/chaintraced-traceback-api-openapi.yml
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
  domain: chaintraced.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:03:40 2027 GMT
  host: www.chaintraced.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api-demo.chaintraced.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ChainTraced Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChainTraced, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChainTraced
provider_slug: chaintraced
slug: chaintraced-domain-security
source_filename: chaintraced-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chaintraced.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-demo.chaintraced.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: chaintraced.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chaintraced/security/chaintraced-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Supply Chain
- Traceability
- Sustainability
- Metals
- Platform
---
