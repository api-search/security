---
api_specs:
- filename: idemeum-openapi-generated.yml
  format: yaml
  label: Idemeum API
  slug: idemeum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/idemeum/openapi/_ae-authored/idemeum-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: idemeum.com
  spf: true
hosts:
- cert_expires: Feb 27 07:45:18 2027 GMT
  host: www.idemeum.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Idemeum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Idemeum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Idemeum
provider_slug: idemeum
slug: idemeum-domain-security
source_filename: idemeum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.idemeum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:45:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: idemeum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/idemeum/security/idemeum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- IT Automation
- Software-as-a-Service
- Ticketing
---
