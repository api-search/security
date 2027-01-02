---
api_specs:
- filename: yapkin-app-account-api-openapi.yml
  format: yaml
  label: Yapkin Account API
  slug: yapkin-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-account-api-openapi.yml
- filename: yapkin-app-flashcards-api-openapi.yml
  format: yaml
  label: Yapkin Flashcards API
  slug: yapkin-app-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-flashcards-api-openapi.yml
- filename: yapkin-app-meanings-api-openapi.yml
  format: yaml
  label: Yapkin Meanings API
  slug: yapkin-app-meanings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-meanings-api-openapi.yml
- filename: yapkin-app-practice-api-openapi.yml
  format: yaml
  label: Yapkin Practice API
  slug: yapkin-app-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yapkin-app/openapi/yapkin-app-practice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yapkin.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 10:44:00 2027 GMT
  host: yapkin.app
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yapkin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yapkin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Yapkin
provider_slug: yapkin-app
slug: yapkin-app-domain-security
source_filename: yapkin-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yapkin.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:44:00 2027 GMT\n  hsts: false\ndomains:\n- domain: yapkin.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yapkin-app/security/yapkin-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- Artificial Intelligence
- Language Learning
- Flashcards
- Mobile App
---
