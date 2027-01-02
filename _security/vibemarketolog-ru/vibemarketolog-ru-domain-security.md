---
api_specs:
- filename: vibemarketolog-ru-account-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Account API
  slug: vibemarketolog-ru-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-account-api-openapi.yml
- filename: vibemarketolog-ru-autopilot-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Autopilot API
  slug: vibemarketolog-ru-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-autopilot-api-openapi.yml
- filename: vibemarketolog-ru-campaigns-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Campaigns API
  slug: vibemarketolog-ru-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-campaigns-api-openapi.yml
- filename: vibemarketolog-ru-discovery-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Discovery API
  slug: vibemarketolog-ru-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-discovery-api-openapi.yml
- filename: vibemarketolog-ru-generate-api-openapi.yml
  format: yaml
  label: Вайб-Маркетолог Generate API
  slug: vibemarketolog-ru-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibemarketolog-ru/openapi/vibemarketolog-ru-generate-api-openapi.yml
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
  domain: vibemarketolog.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 22:54:36 2027 GMT
  host: vibemarketolog.ru
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 15:21:31 2027 GMT
  host: lk.vibemarketolog.ru
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Вайб-Маркетолог Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Вайб-Маркетолог, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Вайб-Маркетолог
provider_slug: vibemarketolog-ru
slug: vibemarketolog-ru-domain-security
source_filename: vibemarketolog-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibemarketolog.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:54:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lk.vibemarketolog.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:21:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: vibemarketolog.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vibemarketolog-ru/security/vibemarketolog-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Artificial Intelligence
- Advertising
- Automation
---
