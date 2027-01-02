---
api_specs:
- filename: klaro-cards-openapi-generated.yml
  format: yaml
  label: Klaro Cards API
  slug: klaro-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaro-cards/openapi/_ae-authored/klaro-cards-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: klaro.cards
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 11:57:17 2027 GMT
  host: www.klaro.cards
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:57:17 2027 GMT
  host: guides.klaro.cards
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:57:17 2027 GMT
  host: yourproject.klaro.cards
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Klaro Cards Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klaro Cards, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Klaro Cards
provider_slug: klaro-cards
slug: klaro-cards-domain-security
source_filename: klaro-cards-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.klaro.cards\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:57:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: guides.klaro.cards\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:57:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: yourproject.klaro.cards\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:57:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: klaro.cards\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/klaro-cards/security/klaro-cards-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Small Business
- Europe
---
