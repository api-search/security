---
api_specs:
- filename: hp-analytics-api-openapi.yml
  format: yaml
  label: HP Analytics API
  slug: hp-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hp/openapi/hp-analytics-api-openapi.yml
- filename: hp-devices-api-openapi.yml
  format: yaml
  label: HP Devices API
  slug: hp-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hp/openapi/hp-devices-api-openapi.yml
- filename: hp-incidents-api-openapi.yml
  format: yaml
  label: HP Incidents API
  slug: hp-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hp/openapi/hp-incidents-api-openapi.yml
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
  domain: hp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.hp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: developers.hp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: daas.api.hp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HP
provider_slug: hp
slug: hp-domain-security
source_filename: hp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\n- host: developers.hp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\n- host: daas.api.hp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hp/security/hp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Computer Hardware
- Device Management
- Printing
- Technology
- Fortune 100
---
