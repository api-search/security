---
api_specs:
- filename: estoca-openapi-generated.yml
  format: yaml
  label: Estoca API
  slug: estoca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estoca/openapi/_ae-authored/estoca-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: estoca.com.br
  spf: true
hosts:
- cert_expires: Feb 20 23:03:44 2027 GMT
  host: www.estoca.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Estoca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Estoca, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Estoca
provider_slug: estoca
slug: estoca-domain-security
source_filename: estoca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.estoca.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:03:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: estoca.com.br\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/estoca/security/estoca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fulfillment
- Logistics
- E-Commerce
- Warehouse Management
- Shipping
- Brazil
---
