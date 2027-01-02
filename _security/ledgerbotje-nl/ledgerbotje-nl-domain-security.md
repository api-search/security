---
api_specs:
- filename: ledgerbotje-nl-app-api-openapi.yml
  format: yaml
  label: Ledger Botje App API
  slug: ledgerbotje-nl-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerbotje-nl/openapi/ledgerbotje-nl-app-api-openapi.yml
- filename: ledgerbotje-nl-well-known-api-openapi.yml
  format: yaml
  label: Ledger Botje .well Known API
  slug: ledgerbotje-nl-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ledgerbotje-nl/openapi/ledgerbotje-nl-well-known-api-openapi.yml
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
  domain: ledgerbotje.nl
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 12:52:14 2027 GMT
  host: ledgerbotje.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ledger Botje Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ledger Botje, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ledger Botje
provider_slug: ledgerbotje-nl
slug: ledgerbotje-nl-domain-security
source_filename: ledgerbotje-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ledgerbotje.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:52:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ledgerbotje.nl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ledgerbotje-nl/security/ledgerbotje-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounting
- Artificial Intelligence
- Automation
- ExactOnline
- Netherlands
---
