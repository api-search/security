---
api_specs:
- filename: customily-authentication-api-openapi.yml
  format: yaml
  label: Customily Authentication API
  slug: customily-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-authentication-api-openapi.yml
- filename: customily-images-api-openapi.yml
  format: yaml
  label: Customily Images API
  slug: customily-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-images-api-openapi.yml
- filename: customily-team-api-openapi.yml
  format: yaml
  label: Customily Team API
  slug: customily-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-team-api-openapi.yml
- filename: customily-templates-api-openapi.yml
  format: yaml
  label: Customily Templates API
  slug: customily-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-templates-api-openapi.yml
- filename: customily-vector-api-openapi.yml
  format: yaml
  label: Customily Vector API
  slug: customily-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-vector-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: customily.com
  spf: true
hosts:
- cert_expires: Feb  9 20:51:10 2027 GMT
  host: www.customily.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Customily Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Customily, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Customily
provider_slug: customily
slug: customily-domain-security
source_filename: customily-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.customily.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: customily.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/customily/security/customily-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Product Personalization
- Print On Demand
- Shopify
- Customization
- Product Customizer
- Canvas Rendering
---
