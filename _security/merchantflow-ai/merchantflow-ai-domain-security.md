---
api_specs:
- filename: merchantflow-ai-metrics-api-openapi.yml
  format: yaml
  label: MerchantFlow Metrics API
  slug: merchantflow-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-metrics-api-openapi.yml
- filename: merchantflow-ai-orders-api-openapi.yml
  format: yaml
  label: MerchantFlow Orders API
  slug: merchantflow-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-orders-api-openapi.yml
- filename: merchantflow-ai-products-api-openapi.yml
  format: yaml
  label: MerchantFlow Products API
  slug: merchantflow-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-products-api-openapi.yml
- filename: merchantflow-ai-profitability-api-openapi.yml
  format: yaml
  label: MerchantFlow Profitability API
  slug: merchantflow-ai-profitability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-profitability-api-openapi.yml
- filename: merchantflow-ai-store-api-openapi.yml
  format: yaml
  label: MerchantFlow Store API
  slug: merchantflow-ai-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-store-api-openapi.yml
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
  domain: merchantflow.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 01:47:18 2027 GMT
  host: merchantflow.ai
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
- cert_expires: Mar  6 01:47:18 2027 GMT
  host: docs.merchantflow.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MerchantFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MerchantFlow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MerchantFlow
provider_slug: merchantflow-ai
slug: merchantflow-ai-domain-security
source_filename: merchantflow-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merchantflow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 01:47:18 2027 GMT\n  hsts: null\n- host: docs.merchantflow.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 01:47:18 2027 GMT\n  hsts: false\ndomains:\n- domain: merchantflow.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merchantflow-ai/security/merchantflow-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Analytics
- Software-as-a-Service
- Profitability
- Shopify
- WooCommerce
---
