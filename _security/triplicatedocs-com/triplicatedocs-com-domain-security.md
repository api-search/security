---
api_specs:
- filename: triplicatedocs-com-container-api-openapi.yml
  format: yaml
  label: Triplicate Container API
  slug: triplicatedocs-com-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-container-api-openapi.yml
- filename: triplicatedocs-com-documents-api-openapi.yml
  format: yaml
  label: Triplicate Documents API
  slug: triplicatedocs-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-documents-api-openapi.yml
- filename: triplicatedocs-com-draft-check-api-openapi.yml
  format: yaml
  label: Triplicate Draft Check API
  slug: triplicatedocs-com-draft-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-draft-check-api-openapi.yml
- filename: triplicatedocs-com-guides-api-openapi.yml
  format: yaml
  label: Triplicate Guides API
  slug: triplicatedocs-com-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-guides-api-openapi.yml
- filename: triplicatedocs-com-hs-api-openapi.yml
  format: yaml
  label: Triplicate Hs API
  slug: triplicatedocs-com-hs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-hs-api-openapi.yml
- filename: triplicatedocs-com-letter-of-credit-api-openapi.yml
  format: yaml
  label: Triplicate Letter Of Credit API
  slug: triplicatedocs-com-letter-of-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-letter-of-credit-api-openapi.yml
- filename: triplicatedocs-com-ports-api-openapi.yml
  format: yaml
  label: Triplicate Ports API
  slug: triplicatedocs-com-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-ports-api-openapi.yml
- filename: triplicatedocs-com-price-api-openapi.yml
  format: yaml
  label: Triplicate Price API
  slug: triplicatedocs-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-price-api-openapi.yml
- filename: triplicatedocs-com-shipment-api-openapi.yml
  format: yaml
  label: Triplicate Shipment API
  slug: triplicatedocs-com-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-shipment-api-openapi.yml
- filename: triplicatedocs-com-shipment-plan-api-openapi.yml
  format: yaml
  label: Triplicate Shipment Plan API
  slug: triplicatedocs-com-shipment-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triplicatedocs-com/openapi/triplicatedocs-com-shipment-plan-api-openapi.yml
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
  domain: triplicatedocs.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 12:36:20 2027 GMT
  host: triplicatedocs.com
  hsts: false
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
- cert_expires: Feb 22 12:35:18 2027 GMT
  host: api.triplicatedocs.com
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
name: Triplicate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Triplicate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Triplicate
provider_slug: triplicatedocs-com
slug: triplicatedocs-com-domain-security
source_filename: triplicatedocs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: triplicatedocs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:36:20 2027 GMT\n  hsts: false\n- host: api.triplicatedocs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:35:18 2027 GMT\n  hsts: null\ndomains:\n- domain: triplicatedocs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triplicatedocs-com/security/triplicatedocs-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shipping Tools
- AI Assistant
- Proforma Invoice
---
