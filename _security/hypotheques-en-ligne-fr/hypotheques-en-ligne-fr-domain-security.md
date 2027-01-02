---
api_specs:
- filename: hypotheques-en-ligne-fr-api-openapi.yml
  format: yaml
  label: Hypothèques en ligne — API Documents Fonciers API
  slug: hypoth-ques-en-ligne-api-documents-fonciers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotheques-en-ligne-fr/openapi/_original/hypotheques-en-ligne-fr-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hypotheques-en-ligne.fr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 10:26:15 2027 GMT
  host: hypotheques-en-ligne.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:26:15 2027 GMT
  host: www.hypotheques-en-ligne.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:07:06 2027 GMT
  host: api.hypotheques-en-ligne.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hypothèques en ligne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hypothèques en ligne, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hypothèques en ligne
provider_slug: hypotheques-en-ligne-fr
slug: hypotheques-en-ligne-fr-domain-security
source_filename: hypotheques-en-ligne-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hypotheques-en-ligne.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.hypotheques-en-ligne.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hypotheques-en-ligne.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:07:06 2027 GMT\n  hsts: null\ndomains:\n- domain: hypotheques-en-ligne.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypotheques-en-ligne-fr/security/hypotheques-en-ligne-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
