---
api_specs:
- filename: flyweel-co-openapi-generated.yml
  format: yaml
  label: Flyweel API
  slug: flyweel-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flyweel-co/openapi/_ae-authored/flyweel-co-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flyweel.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  2 06:15:43 2027 GMT
  host: flyweel.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 06:15:43 2027 GMT
  host: www.flyweel.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 06:15:43 2027 GMT
  host: api.flyweel.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flyweel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flyweel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Flyweel
provider_slug: flyweel-co
slug: flyweel-co-domain-security
source_filename: flyweel-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flyweel.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.flyweel.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.flyweel.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:15:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flyweel.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flyweel-co/security/flyweel-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising Finance
- Capital Cards
- Debit Cards
- Invoice Reconciliation
- Enterprise Saas
---
