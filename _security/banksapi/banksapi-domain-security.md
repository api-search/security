---
api_specs:
- filename: banksapi-openapi-generated.yml
  format: yaml
  label: fineconomy API
  slug: banksapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banksapi/openapi/_ae-authored/banksapi-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "a-trust.at"
  - 0 issue "geotrust.com"
  - 0 issue "bank-verlag.de"
  - 0 issue "buypass.com"
  - 0 issue "pki.goog"
  - 0 issuewild "geotrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: banksapi.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: Jan 31 11:00:27 2027 GMT
  host: banksapi.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:50:22 2027 GMT
  host: docs.banksapi.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: fineconomy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fineconomy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: fineconomy
provider_slug: banksapi
slug: banksapi-domain-security
source_filename: banksapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: banksapi.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 11:00:27 2027 GMT\n  hsts: false\n- host: docs.banksapi.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:50:22 2027 GMT\n  hsts: false\ndomains:\n- domain: banksapi.de\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"a-trust.at\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"bank-verlag.de\"\n  - 0 issue \"buypass.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"geotrust.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banksapi/security/banksapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Fintech
- Payments
- Data Analytics
---
