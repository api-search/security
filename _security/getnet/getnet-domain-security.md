---
api_specs:
- filename: webook-sap
  format: yaml
  label: Getnet SAP Immediate Delivery APIs
  slug: getnet-sap-immediate-delivery
  spec_type: AsyncAPI
  url: https://docs.globalgetnet.com/en/products/sap-immediate-delivery/webook-sap
- filename: getnet-openapi-generated.yml
  format: yaml
  label: Getnet API
  slug: getnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getnet/openapi/_ae-authored/getnet-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: getnet.com.br
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: globalgetnet.com
  spf: true
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: site.getnet.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: docs.globalgetnet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.getnet.com.br
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Getnet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Getnet, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Getnet
provider_slug: getnet
slug: getnet-domain-security
source_filename: getnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: site.getnet.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.globalgetnet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getnet.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: getnet.com.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: globalgetnet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getnet/security/getnet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Acquirer
- Brazil
- Latin America
- Santander
- E-Commerce
- In-Store Payments
- Point-of-Sale
- Pix
- Boleto
- Cards
- 3D
- Tokenization
- Marketplace
- Split Payments
- Payment Links
- Web Checkout
- Onboarding
- Chargebacks
- Webhook
- OAuth
- Agentic Commerce
- MCP
- Authentication
---
