---
api_specs:
- filename: 31huiyi-openapi.postman_collection.json
  format: json
  label: 31 OpenAPI
  slug: 31huiyi-openapi
  spec_type: Postman
  url: https://artifacts.apis.io/31huiyi/postman/31huiyi-openapi.postman_collection.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 31huiyi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 01:53:21 2027 GMT
  host: www.31huiyi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api-help.31huiyi.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  3 01:53:21 2027 GMT
  host: 31api.31huiyi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 31huiyi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 31huiyi, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 31huiyi
provider_slug: 31huiyi
slug: 31huiyi-domain-security
source_filename: 31huiyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.31huiyi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 01:53:21 2027 GMT\n  hsts: false\n- host: api-help.31huiyi.com\n  https_record:\n    present: false\n  https: false\n- host: 31api.31huiyi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 01:53:21 2027 GMT\n  hsts: null\ndomains:\n- domain: 31huiyi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/31huiyi/security/31huiyi-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Event
- Event Management
- Conferences
- Exhibitions
- Registration
- Check-in
- Scheduling
- Ticketing
- Software-as-a-Service
- China
---
