---
api_specs:
- filename: ko-fi-asyncapi.yml
  format: yaml
  label: Ko-fi Webhook
  slug: ko-fi-webhook
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/ko-fi/asyncapi/ko-fi-asyncapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: ko-fi.com
  spf: true
hosts:
- cert_expires: Jan 24 21:27:35 2027 GMT
  host: ko-fi.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb  8 23:42:23 2027 GMT
  host: help.ko-fi.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ko-fi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ko-fi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ko-fi
provider_slug: ko-fi
slug: ko-fi-domain-security
source_filename: ko-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ko-fi.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 21:27:35 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: help.ko-fi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:42:23 2027 GMT\n  hsts: null\ndomains:\n- domain: ko-fi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ko-fi/security/ko-fi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Creator Economy
- Donations
- Tips
- Membership
- Shop
- Payments
- Webhook
- Creator Monetization
---
