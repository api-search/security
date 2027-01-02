---
api_specs:
- filename: easebuzz-openapi-generated.yml
  format: yaml
  label: Easebuzz API
  slug: easebuzz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easebuzz/openapi/_ae-authored/easebuzz-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: easebuzz.in
  spf: true
hosts:
- cert_expires: May 21 12:28:49 2027 GMT
  host: easebuzz.in
  hsts: true
  hsts_max_age: 7776000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 13 08:32:00 2027 GMT
  host: docs.easebuzz.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 21 12:28:49 2027 GMT
  host: pay.easebuzz.in
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Easebuzz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easebuzz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Easebuzz
provider_slug: easebuzz
slug: easebuzz-domain-security
source_filename: easebuzz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: easebuzz.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 12:28:49 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\n- host: docs.easebuzz.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:32:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pay.easebuzz.in\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 12:28:49 2027 GMT\n  hsts: false\ndomains:\n- domain: easebuzz.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easebuzz/security/easebuzz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Payment Gateway
- Payouts
- Banking
- India
- UPI
- Subscription
- SDK
---
