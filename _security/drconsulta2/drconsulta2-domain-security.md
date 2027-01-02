---
api_specs:
- filename: drconsulta2-autentica-o-api-openapi.yml
  format: yaml
  label: Drconsulta2 Autenticação API
  slug: drconsulta2-autentica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drconsulta2/openapi/drconsulta2-autentica-o-api-openapi.yml
- filename: drconsulta2-oracle-api-openapi.yml
  format: yaml
  label: Drconsulta2 Oracle API
  slug: drconsulta2-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drconsulta2/openapi/drconsulta2-oracle-api-openapi.yml
- filename: drconsulta2-s2-api-openapi.yml
  format: yaml
  label: Drconsulta2 S2 API
  slug: drconsulta2-s2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drconsulta2/openapi/drconsulta2-s2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: drconsulta.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - slack
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: drconsulta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:04:44 2027 GMT
  host: integracaoprodutosapi.drconsulta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Drconsulta2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drconsulta2, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Drconsulta2
provider_slug: drconsulta2
slug: drconsulta2-domain-security
source_filename: drconsulta2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drconsulta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\n- host: integracaoprodutosapi.drconsulta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:04:44 2027 GMT\n  hsts: null\ndomains:\n- domain: drconsulta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drconsulta2/security/drconsulta2-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
