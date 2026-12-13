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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: www.proxyai.app
    published: true
  dnssec: true
  domain: proxyai.app
  spf: true
hosts:
- cert_expires: Dec 31 19:51:16 2026 GMT
  host: proxyai.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProxyAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProxyAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ProxyAI
provider_slug: proxyai-app
slug: proxyai-app-domain-security
source_filename: proxyai-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxyai.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 19:51:16 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proxyai.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: www.proxyai.app\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/proxyai-app/security/proxyai-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Multi-Channel
- Software-as-a-Service
---
