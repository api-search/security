---
api_specs:
- filename: makerradar-io-account-api-openapi.yml
  format: yaml
  label: MakerRadar Account API
  slug: makerradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-account-api-openapi.yml
- filename: makerradar-io-billing-api-openapi.yml
  format: yaml
  label: MakerRadar Billing API
  slug: makerradar-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-billing-api-openapi.yml
- filename: makerradar-io-blog-api-openapi.yml
  format: yaml
  label: MakerRadar Blog API
  slug: makerradar-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-blog-api-openapi.yml
- filename: makerradar-io-categories-api-openapi.yml
  format: yaml
  label: MakerRadar Categories API
  slug: makerradar-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-categories-api-openapi.yml
- filename: makerradar-io-collections-api-openapi.yml
  format: yaml
  label: MakerRadar Collections API
  slug: makerradar-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-collections-api-openapi.yml
- filename: makerradar-io-drafts-api-openapi.yml
  format: yaml
  label: MakerRadar Drafts API
  slug: makerradar-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-drafts-api-openapi.yml
- filename: makerradar-io-honors-api-openapi.yml
  format: yaml
  label: MakerRadar Honors API
  slug: makerradar-io-honors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-honors-api-openapi.yml
- filename: makerradar-io-launches-api-openapi.yml
  format: yaml
  label: MakerRadar Launches API
  slug: makerradar-io-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-launches-api-openapi.yml
- filename: makerradar-io-makers-api-openapi.yml
  format: yaml
  label: MakerRadar Makers API
  slug: makerradar-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-makers-api-openapi.yml
- filename: makerradar-io-products-api-openapi.yml
  format: yaml
  label: MakerRadar Products API
  slug: makerradar-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-products-api-openapi.yml
- filename: makerradar-io-reference-api-openapi.yml
  format: yaml
  label: MakerRadar Reference API
  slug: makerradar-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reference-api-openapi.yml
- filename: makerradar-io-reports-api-openapi.yml
  format: yaml
  label: MakerRadar Reports API
  slug: makerradar-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reports-api-openapi.yml
- filename: makerradar-io-taxonomy-api-openapi.yml
  format: yaml
  label: MakerRadar Taxonomy API
  slug: makerradar-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-taxonomy-api-openapi.yml
- filename: makerradar-io-tools-api-openapi.yml
  format: yaml
  label: MakerRadar Tools API
  slug: makerradar-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - mcp
      - h2
      target: api.makerradar.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: makerradar.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:47:46 2027 GMT
  host: makerradar.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MakerRadar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MakerRadar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MakerRadar
provider_slug: makerradar-io
slug: makerradar-io-domain-security
source_filename: makerradar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makerradar.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:47:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: makerradar.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: api.makerradar.io\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/makerradar-io/security/makerradar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Product Launches
- Startup Directory
- Software-as-a-Service
- Developer Tools
- Community
- MCP
---
