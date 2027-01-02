---
api_specs:
- filename: crivum-org-avaliacoes-api-openapi.yml
  format: yaml
  label: Crivum Avaliacoes API
  slug: crivum-org-avaliacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crivum-org/openapi/crivum-org-avaliacoes-api-openapi.yml
- filename: crivum-org-criterios-api-openapi.yml
  format: yaml
  label: Crivum Criterios API
  slug: crivum-org-criterios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crivum-org/openapi/crivum-org-criterios-api-openapi.yml
- filename: crivum-org-records-api-openapi.yml
  format: yaml
  label: Crivum Records API
  slug: crivum-org-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crivum-org/openapi/crivum-org-records-api-openapi.yml
- filename: crivum-org-saldo-api-openapi.yml
  format: yaml
  label: Crivum Saldo API
  slug: crivum-org-saldo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crivum-org/openapi/crivum-org-saldo-api-openapi.yml
- filename: crivum-org-triagem-api-openapi.yml
  format: yaml
  label: Crivum Triagem API
  slug: crivum-org-triagem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crivum-org/openapi/crivum-org-triagem-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crivum.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: crivum.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 20 22:40:38 2027 GMT
  host: crivum.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:02:01 2027 GMT
  host: crivum.dev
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
name: Crivum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crivum, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crivum
provider_slug: crivum-org
slug: crivum-org-domain-security
source_filename: crivum-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crivum.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:40:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: crivum.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:02:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: crivum.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: crivum.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crivum-org/security/crivum-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Platform
- Evaluation
- Publishing
- Artificial Intelligence
- Portuguese
---
