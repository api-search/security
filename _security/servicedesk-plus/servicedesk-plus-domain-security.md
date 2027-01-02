---
api_specs:
- filename: servicedesk-plus-requests-api-openapi.yml
  format: yaml
  label: ManageEngine ServiceDesk Plus Requests API
  slug: servicedesk-plus-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servicedesk-plus/openapi/servicedesk-plus-requests-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manageengine.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manageengine.eu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.manageengine.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 23:59:59 2027 GMT
  host: sdpondemand.manageengine.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: sdpondemand.manageengine.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ManageEngine ServiceDesk Plus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManageEngine ServiceDesk Plus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ManageEngine ServiceDesk Plus
provider_slug: servicedesk-plus
slug: servicedesk-plus-domain-security
source_filename: servicedesk-plus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.manageengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: sdpondemand.manageengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 23:59:59 2027 GMT\n  hsts: null\n- host: sdpondemand.manageengine.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: manageengine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: manageengine.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/servicedesk-plus/security/servicedesk-plus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ITSM
- Help Desk
- Incident Management
- Asset Management
- CMDB
---
