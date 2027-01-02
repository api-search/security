---
api_specs:
- filename: clonelyapp-com-copies-api-openapi.yml
  format: yaml
  label: Clonely Shopify App Copies API
  slug: clonelyapp-com-copies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clonelyapp-com/openapi/clonelyapp-com-copies-api-openapi.yml
- filename: clonelyapp-com-products-api-openapi.yml
  format: yaml
  label: Clonely Shopify App Products API
  slug: clonelyapp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clonelyapp-com/openapi/clonelyapp-com-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clonelyapp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 02:10:17 2027 GMT
  host: clonelyapp.com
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
- cert_expires: Mar  8 02:10:17 2027 GMT
  host: app.clonelyapp.com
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
name: Clonely Shopify App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clonely Shopify App, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clonely Shopify App
provider_slug: clonelyapp-com
slug: clonelyapp-com-domain-security
source_filename: clonelyapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clonelyapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 02:10:17 2027 GMT\n  hsts: false\n- host: app.clonelyapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 02:10:17 2027 GMT\n  hsts: false\ndomains:\n- domain: clonelyapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clonelyapp-com/security/clonelyapp-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Shopify
- E-Commerce
- Bulk‑copy
- Product‑cloning
- Automation
---
