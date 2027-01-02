---
api_specs:
- filename: ahmed-abdelhamed-com-currencies-api-openapi.yml
  format: yaml
  label: Tafqeet Currencies API
  slug: ahmed-abdelhamed-com-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ahmed-abdelhamed-com/openapi/ahmed-abdelhamed-com-currencies-api-openapi.yml
- filename: ahmed-abdelhamed-com-tafqeet-api-openapi.yml
  format: yaml
  label: Tafqeet Tafqeet API
  slug: ahmed-abdelhamed-com-tafqeet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ahmed-abdelhamed-com/openapi/ahmed-abdelhamed-com-tafqeet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ahmed-abdelhamed.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 15:28:19 2027 GMT
  host: ahmed-abdelhamed.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tafqeet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tafqeet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tafqeet
provider_slug: ahmed-abdelhamed-com
slug: ahmed-abdelhamed-com-domain-security
source_filename: ahmed-abdelhamed-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ahmed-abdelhamed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:28:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ahmed-abdelhamed.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ahmed-abdelhamed-com/security/ahmed-abdelhamed-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Localization
- Numbers
---
