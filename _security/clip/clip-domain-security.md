---
api_specs:
- filename: clip-openapi-generated.yml
  format: yaml
  label: Clip API
  slug: clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clip/openapi/_ae-authored/clip-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: clip.mx
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: payclip.com
  spf: true
hosts:
- cert_expires: Jan 12 12:32:12 2027 GMT
  host: www.clip.mx
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:56:01 2027 GMT
  host: www.payclip.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 20:20:08 2027 GMT
  host: developer.clip.mx
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clip, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clip
provider_slug: clip
slug: clip-domain-security
source_filename: clip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clip.mx\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 12:32:12 2027 GMT\n  hsts: false\n- host: www.payclip.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:56:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.clip.mx\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:20:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clip.mx\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: payclip.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clip/security/clip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Acquiring
- SMB Payments
- Point-of-Sale
- mPOS
- Tap to Pay
- Card Acceptance
- Checkout
- Payment Gateway
- Payment Links
- Mexico
- Latin America
- Fintech
- PCI
---
