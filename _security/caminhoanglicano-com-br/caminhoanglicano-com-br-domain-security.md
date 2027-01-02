---
api_specs:
- filename: caminhoanglicano-com-br-openapi-generated.yml
  format: yaml
  label: Caminho Anglicano API
  slug: caminhoanglicano-com-br-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caminhoanglicano-com-br/openapi/_ae-authored/caminhoanglicano-com-br-openapi-generated.yml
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
  domain: caminhoanglicano.com.br
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 23:32:24 2027 GMT
  host: caminhoanglicano.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 17:33:09 2027 GMT
  host: api.caminhoanglicano.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Caminho Anglicano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caminho Anglicano, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Caminho Anglicano
provider_slug: caminhoanglicano-com-br
slug: caminhoanglicano-com-br-domain-security
source_filename: caminhoanglicano-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caminhoanglicano.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:32:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.caminhoanglicano.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:33:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: caminhoanglicano.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caminhoanglicano-com-br/security/caminhoanglicano-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Anglican
- Community
- Brazil
- Religion
- Digital Portal
- Churches
---
