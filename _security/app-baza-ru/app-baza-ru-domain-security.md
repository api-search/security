---
api_specs:
- filename: app-baza-ru-public-php-api-openapi.yml
  format: yaml
  label: App-Baza Public.php API
  slug: app-baza-ru-public-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/app-baza-ru/openapi/app-baza-ru-public-php-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: app-baza.ru
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 20:01:53 2027 GMT
  host: app-baza.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: App-Baza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for App-Baza, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: App-Baza
provider_slug: app-baza-ru
slug: app-baza-ru-domain-security
source_filename: app-baza-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: app-baza.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 20:01:53 2027 GMT\n  hsts: false\ndomains:\n- domain: app-baza.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/app-baza-ru/security/app-baza-ru-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- CRM
- Artificial Intelligence
- MCP
- Chatbots
- CAD
- Video
- Russia
- Booking
---
