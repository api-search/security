---
api_specs:
- filename: alien-openapi-generated.yml
  format: yaml
  label: Alien API
  slug: alien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alien/openapi/_ae-authored/alien-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: alien.org
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: alien-api.com
  spf: false
hosts:
- cert_expires: Jan 29 02:22:14 2027 GMT
  host: alien.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  1 07:57:55 2027 GMT
  host: docs.alien.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:41:37 2027 GMT
  host: sso.alien-api.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Alien Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alien, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Alien
provider_slug: alien
slug: alien-domain-security
source_filename: alien-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alien.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.alien.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:57:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sso.alien-api.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:41:37 2027 GMT\n  hsts: null\ndomains:\n- domain: alien.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: alien-api.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alien/security/alien-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Identity
- Authentication
- OAuth
- OpenID Connect
- Proof of Humanity
- Blockchain
- Solana
- Agents
---
