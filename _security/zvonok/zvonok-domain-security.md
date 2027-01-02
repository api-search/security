---
api_specs:
- filename: zvonok-default-api-openapi.yml
  format: yaml
  label: Zvonok Абонентские номера API
  slug: zvonok-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvonok/openapi/zvonok-default-api-openapi.yml
- filename: zvonok-sip-api-openapi.yml
  format: yaml
  label: Zvonok SIP Линии API
  slug: zvonok-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvonok/openapi/zvonok-sip-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zvonok.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 20 08:08:36 2027 GMT
  host: zvonok.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 14:21:50 2027 GMT
  host: api-docs.zvonok.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 08:08:36 2027 GMT
  host: api.zvonok.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zvonok Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zvonok, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Zvonok
provider_slug: zvonok
slug: zvonok-domain-security
source_filename: zvonok-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zvonok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:08:36 2027 GMT\n  hsts: false\n- host: api-docs.zvonok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:21:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.zvonok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:08:36 2027 GMT\n  hsts: null\ndomains:\n- domain: zvonok.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zvonok/security/zvonok-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Telephony
- Automation
- Artificial Intelligence
- Marketing
- Sales
---
