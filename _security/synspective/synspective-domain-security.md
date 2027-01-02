---
api_specs:
- filename: synspective-archive-order-api-openapi.yml
  format: yaml
  label: Synspective Archive Order API
  slug: synspective-archive-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-archive-order-api-openapi.yml
- filename: synspective-catalog-api-openapi.yml
  format: yaml
  label: Synspective Catalog API
  slug: synspective-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-catalog-api-openapi.yml
- filename: synspective-order-api-openapi.yml
  format: yaml
  label: Synspective Order API
  slug: synspective-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-order-api-openapi.yml
- filename: synspective-product-data-api-openapi.yml
  format: yaml
  label: Synspective Product Data API
  slug: synspective-product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-product-data-api-openapi.yml
- filename: synspective-tasking-api-openapi.yml
  format: yaml
  label: Synspective Tasking API
  slug: synspective-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-tasking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: synspective.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - slack
hosts:
- cert_expires: Mar 16 07:34:49 2027 GMT
  host: www.synspective.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Synspective Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synspective, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Synspective
provider_slug: synspective
slug: synspective-domain-security
source_filename: synspective-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synspective.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:34:49 2027 GMT\n  hsts: null\ndomains:\n- domain: synspective.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synspective/security/synspective-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Satellite
- Earth Observation
- SAR
- Geospatial
- Remote Sensing
- Space
- Disaster Response
---
