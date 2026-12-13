---
api_specs:
- filename: asyncapi.yml
  format: yaml
  label: Gumroad v2 API
  slug: v2-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/gumroad/refs/heads/main/asyncapi.yml
- filename: gumroad-openapi-generated.yml
  format: yaml
  label: Gumroad API
  slug: gumroad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumroad/openapi/_ae-authored/gumroad-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: gumroad.com
  spf: true
hosts:
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: gumroad.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: app.gumroad.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 22:47:34 2027 GMT
  host: api.gumroad.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gumroad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gumroad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gumroad
provider_slug: gumroad
slug: gumroad-domain-security
source_filename: gumroad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gumroad.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.gumroad.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: false\n- host: api.gumroad.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 22:47:34 2027 GMT\n  hsts: null\ndomains:\n- domain: gumroad.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gumroad/security/gumroad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Commerce
- Creator Economy
- Digital Products
- Membership
- License Keys
- Affiliates
- E-Commerce
---
