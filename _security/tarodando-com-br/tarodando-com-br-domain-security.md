---
api_specs:
- filename: tarodando-com-br-openapi-generated.yml
  format: yaml
  label: Tá Rodando API
  slug: tarodando-com-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarodando-com-br/openapi/_ae-authored/tarodando-com-br-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tarodando.com.br
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:48:07 2027 GMT
  host: tarodando.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tá Rodando Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tá Rodando, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tá Rodando
provider_slug: tarodando-com-br
slug: tarodando-com-br-domain-security
source_filename: tarodando-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tarodando.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:48:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tarodando.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tarodando-com-br/security/tarodando-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
