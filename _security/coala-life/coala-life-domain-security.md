---
api_specs:
- filename: coala-life-patientsessions-api-openapi.yml
  format: yaml
  label: Coala Life Patient Sessions API
  slug: coala-life-patientsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coala-life/openapi/coala-life-patientsessions-api-openapi.yml
- filename: coala-life-platform-api-api-openapi.yml
  format: yaml
  label: Coala Life Platform.Api API
  slug: coala-life-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coala-life/openapi/coala-life-platform-api-api-openapi.yml
- filename: coala-life-sessions-api-openapi.yml
  format: yaml
  label: Coala Life Sessions API
  slug: coala-life-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coala-life/openapi/coala-life-sessions-api-openapi.yml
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
  domain: coalalife.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coalasolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jan 22 19:45:00 2027 GMT
  host: www.coalalife.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 15:10:19 2027 GMT
  host: coalasolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.coalasolutions.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coala Life Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coala Life, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coala Life
provider_slug: coala-life
slug: coala-life-domain-security
source_filename: coala-life-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coalalife.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:45:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: coalasolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:10:19 2027 GMT\n  hsts: false\n- host: api.coalasolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coalalife.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: coalasolutions.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coala-life/security/coala-life-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Cardiology
- Remote Monitoring
- Digital Health
---
