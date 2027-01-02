---
api_specs:
- filename: dewu-poizon-openapi-generated.yml
  format: yaml
  label: Dewu (POIZON) API
  slug: dewu-poizon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dewu-poizon/openapi/_ae-authored/dewu-poizon-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: dewu.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: poizon.com
  spf: true
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: dewu.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: May 22 23:59:59 2027 GMT
  host: www.poizon.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dewu (POIZON) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dewu (POIZON), probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dewu (POIZON)
provider_slug: dewu-poizon
slug: dewu-poizon-domain-security
source_filename: dewu-poizon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dewu.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\n- host: www.poizon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dewu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n- domain: poizon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dewu-poizon/security/dewu-poizon-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Technology
- E-Commerce
- Marketplace
- Retail
- Sneakers
- Luxury Goods
- Authentication
- China
---
