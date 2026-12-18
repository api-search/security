---
api_specs:
- filename: 23247703-e58ccc9b-ed40-40f7-8b11-7c40bbf19c33
  format: yaml
  label: Digi Onboarding API (Legajos)
  slug: digi-onboarding-api
  spec_type: Postman
  url: https://www.postman.com/cloudy-firefly-438699/workspace/onboarding-public/collection/23247703-e58ccc9b-ed40-40f7-8b11-7c40bbf19c33
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: digitech.la
  spf: true
hosts:
- cert_expires: Feb 18 03:04:09 2027 GMT
  host: digitech.la
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Digi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Digi
provider_slug: digi
slug: digi-domain-security
source_filename: digi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: digitech.la\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:04:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: digitech.la\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digi/security/digi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Digital Onboarding
- KYC
- Identity Verification
- Open Banking
- Credit Scoring
- Fraud Prevention
- Latin America
---
