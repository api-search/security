---
api_specs:
- filename: dyneti-technologies-openapi-generated.yml
  format: yaml
  label: Dyneti Technologies API
  slug: dyneti-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyneti-technologies/openapi/_ae-authored/dyneti-technologies-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dyneti.com
  spf: true
hosts:
- cert_expires: Jan 21 00:30:15 2027 GMT
  host: www.dyneti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dyneti Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dyneti Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dyneti Technologies
provider_slug: dyneti-technologies
slug: dyneti-technologies-domain-security
source_filename: dyneti-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dyneti.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:30:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dyneti.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dyneti-technologies/security/dyneti-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Credit Card Scanning
- Fraud Prevention
- Checkout Conversion
- Payments
---
