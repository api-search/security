---
api_specs:
- filename: xonta-ru-calendar-api-openapi.yml
  format: yaml
  label: Xonta Calendar API
  slug: xonta-ru-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-calendar-api-openapi.yml
- filename: xonta-ru-documents-api-openapi.yml
  format: yaml
  label: Xonta Documents API
  slug: xonta-ru-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-documents-api-openapi.yml
- filename: xonta-ru-requisites-api-openapi.yml
  format: yaml
  label: Xonta Requisites API
  slug: xonta-ru-requisites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-requisites-api-openapi.yml
- filename: xonta-ru-text-api-openapi.yml
  format: yaml
  label: Xonta Text API
  slug: xonta-ru-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-text-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xonta.ru
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 12:38:48 2027 GMT
  host: xonta.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 09:35:17 2027 GMT
  host: mcp.xonta.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xonta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xonta, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xonta
provider_slug: xonta-ru
slug: xonta-ru-domain-security
source_filename: xonta-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xonta.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:38:48 2027 GMT\n  hsts: false\n- host: mcp.xonta.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:35:17 2027 GMT\n  hsts: false\ndomains:\n- domain: xonta.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xonta-ru/security/xonta-ru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Artificial Intelligence
- Agents
- B2B
- Russian
---
