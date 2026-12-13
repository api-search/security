---
api_specs:
- filename: noon-analytics-api-openapi.yml
  format: yaml
  label: Noon Analytics API
  slug: noon-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-analytics-api-openapi.yml
- filename: noon-article-api-openapi.yml
  format: yaml
  label: Noon Article API
  slug: noon-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-article-api-openapi.yml
- filename: noon-category-api-openapi.yml
  format: yaml
  label: Noon Category API
  slug: noon-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-category-api-openapi.yml
- filename: noon-category-group-api-openapi.yml
  format: yaml
  label: Noon Category Group API
  slug: noon-category-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-category-group-api-openapi.yml
- filename: noon-faq-api-openapi.yml
  format: yaml
  label: Noon Faq API
  slug: noon-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-faq-api-openapi.yml
- filename: noon-feedback-api-openapi.yml
  format: yaml
  label: Noon Feedback API
  slug: noon-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-feedback-api-openapi.yml
- filename: noon-journey-api-openapi.yml
  format: yaml
  label: Noon Journey API
  slug: noon-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-journey-api-openapi.yml
- filename: noon-search-api-openapi.yml
  format: yaml
  label: Noon Search API
  slug: noon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-search-api-openapi.yml
- filename: noon-system-api-openapi.yml
  format: yaml
  label: Noon System API
  slug: noon-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-system-api-openapi.yml
- filename: noon-ticket-api-openapi.yml
  format: yaml
  label: Noon Ticket API
  slug: noon-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noon/openapi/noon-ticket-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: noon.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: noon.partners
  spf: false
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: www.noon.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: helpcenter.noon.partners
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Noon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Noon, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Noon
provider_slug: noon
slug: noon-domain-security
source_filename: noon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.noon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\n- host: helpcenter.noon.partners\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: noon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: noon.partners\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noon/security/noon-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Marketplace
- Retail
- Online Shopping
- MENA
- Middle East
- United Arab Emirates
- Saudi Arabia
- Egypt
- Dubai
- Sellers
- Food Delivery
- Q-Commerce
- Grocery Delivery
- Payments
- Digital Wallet
- Logistics
- Last Mile Delivery
- Super App
---
