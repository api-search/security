---
api_specs:
- filename: iost-openapi-generated.yml
  format: yaml
  label: IOST API
  slug: iost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iost/openapi/_ae-authored/iost-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
hosts:
- cert_expires: Feb 16 05:16:56 2027 GMT
  host: forgeglobal.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IOST Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IOST, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IOST
provider_slug: iost
slug: iost-domain-security
source_filename: iost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:16:56 2027 GMT\n  hsts: null\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iost/security/iost-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Tokenization
- Payments
- Decentralized Applications
- Infrastructure
---
