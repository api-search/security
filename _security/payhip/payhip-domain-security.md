---
api_specs:
- filename: payhip-coupons-api-openapi.yml
  format: yaml
  label: Payhip Coupons API
  slug: payhip-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payhip/openapi/payhip-coupons-api-openapi.yml
- filename: payhip-license-keys-api-openapi.yml
  format: yaml
  label: Payhip License Keys API
  slug: payhip-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payhip/openapi/payhip-license-keys-api-openapi.yml
- filename: payhip-payhip-api-api-openapi.yml
  format: yaml
  label: Payhip Payhip API
  slug: payhip-payhip-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payhip/openapi/payhip-payhip-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: payhip.com
  spf: true
hosts:
- cert_expires: Feb  7 05:37:28 2027 GMT
  host: payhip.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Payhip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payhip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Payhip
provider_slug: payhip
slug: payhip-domain-security
source_filename: payhip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payhip.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:37:28 2027 GMT\n  hsts: null\ndomains:\n- domain: payhip.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payhip/security/payhip-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Digital Products
- Membership
- Creators
- Coupons
- License Keys
- Webhook
- Payments
---
