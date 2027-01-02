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
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:contact@synaltix.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: thmenu.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: thmenu.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 18:43:13 2027 GMT
  host: thmenu.com
  hsts: true
  hsts_max_age: 15552000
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
name: Thmenu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thmenu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Thmenu
provider_slug: thmenu-com
slug: thmenu-com-domain-security
source_filename: thmenu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thmenu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thmenu.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:contact@synaltix.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: thmenu.com\n      alpn:\n   \
  \   - h2\n    agents: []\n"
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
