---
api_specs:
- filename: proxyai-app-checkout-sessions-api-openapi.yml
  format: yaml
  label: ProxyAI Checkout Sessions API
  slug: proxyai-app-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-checkout-sessions-api-openapi.yml
- filename: proxyai-app-products-api-openapi.yml
  format: yaml
  label: ProxyAI Products API
  slug: proxyai-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-products-api-openapi.yml
- filename: proxyai-app-proxyai-api-and-product-checkout-payments-api-openapi.yml
  format: yaml
  label: ProxyAI ProxyAI API And Product Checkout Payments API
  slug: proxyai-app-proxyai-api-and-product-checkout-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-proxyai-api-and-product-checkout-payments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.proxyai.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: proxyai.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 21:10:29 2027 GMT
  host: proxyai.app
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
- cert_expires: Feb 22 19:16:07 2027 GMT
  host: www.proxyai.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ProxyAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProxyAI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ProxyAI
provider_slug: proxyai-app
slug: proxyai-app-domain-security
source_filename: proxyai-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxyai.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:10:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.proxyai.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:16:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proxyai.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.proxyai.app\n\
  \      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/proxyai-app/security/proxyai-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Multi-Channel
- Software-as-a-Service
---
