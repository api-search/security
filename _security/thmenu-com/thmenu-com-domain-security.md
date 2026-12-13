---
api_specs:
- filename: thmenu-com-faq-api-openapi.yml
  format: yaml
  label: Thmenu FAQ API
  slug: thmenu-com-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-faq-api-openapi.yml
- filename: thmenu-com-pricing-api-openapi.yml
  format: yaml
  label: Thmenu Pricing API
  slug: thmenu-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-pricing-api-openapi.yml
- filename: thmenu-com-static-api-openapi.yml
  format: yaml
  label: Thmenu Static API
  slug: thmenu-com-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thmenu-com/openapi/thmenu-com-static-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-26'
    index:
    - alpn:
      - h2
      target: thmenu.com
    published: true
  dnssec: true
  domain: thmenu.com
  spf: true
hosts:
- cert_expires: Feb  9 18:43:13 2027 GMT
  host: thmenu.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Thmenu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thmenu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Thmenu
provider_slug: thmenu-com
slug: thmenu-com-domain-security
source_filename: thmenu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thmenu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: thmenu.com\n  dnssec: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: true\n    index:\n    - target: thmenu.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/thmenu-com/security/thmenu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- QR menus
- Table ordering
- Digital Menu
- Payments
- Loyalty
- Reservations
- Artificial Intelligence
---
