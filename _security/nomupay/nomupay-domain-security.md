---
api_specs:
- filename: nomupay-openapi-generated.yml
  format: yaml
  label: Nomupay API
  slug: nomupay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomupay/openapi/_ae-authored/nomupay-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nomupay.com
  spf: true
hosts:
- cert_expires: Feb  5 18:21:54 2027 GMT
  host: nomupay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nomupay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomupay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nomupay
provider_slug: nomupay
slug: nomupay-domain-security
source_filename: nomupay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nomupay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:21:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nomupay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomupay/security/nomupay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Global
- Software-as-a-Service
---
