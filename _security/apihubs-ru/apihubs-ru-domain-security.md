---
api_specs:
- filename: apihubs-ru-default-api-openapi.yml
  format: yaml
  label: apihubs-ru Агент API
  slug: apihubs-ru-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apihubs-ru/openapi/apihubs-ru-default-api-openapi.yml
- filename: apihubs-ru-llm-api-openapi.yml
  format: yaml
  label: apihubs-ru LLM API
  slug: apihubs-ru-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apihubs-ru/openapi/apihubs-ru-llm-api-openapi.yml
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
  domain: apihubs.ru
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 09:44:52 2027 GMT
  host: apihubs.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 09:44:52 2027 GMT
  host: docs.apihubs.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 09:44:52 2027 GMT
  host: api.apihubs.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: apihubs-ru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for apihubs-ru, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: apihubs-ru
provider_slug: apihubs-ru
slug: apihubs-ru-domain-security
source_filename: apihubs-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apihubs.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:44:52 2027 GMT\n  hsts: false\n- host: docs.apihubs.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:44:52 2027 GMT\n  hsts: false\n- host: api.apihubs.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:44:52 2027 GMT\n  hsts: null\ndomains:\n- domain: apihubs.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apihubs-ru/security/apihubs-ru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Russian
- Software-as-a-Service
---
