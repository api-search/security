---
api_specs:
- filename: tollbridge-app-paid-api-openapi.yml
  format: yaml
  label: Tollbridge Paid API
  slug: tollbridge-app-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollbridge-app/openapi/tollbridge-app-paid-api-openapi.yml
- filename: tollbridge-app-platform-api-openapi.yml
  format: yaml
  label: Tollbridge Platform API
  slug: tollbridge-app-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollbridge-app/openapi/tollbridge-app-platform-api-openapi.yml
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
  domain: tollbridge.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 03:08:14 2027 GMT
  host: tollbridge.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 08:45:27 2027 GMT
  host: api.tollbridge.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tollbridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tollbridge, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tollbridge
provider_slug: tollbridge-app
slug: tollbridge-app-domain-security
source_filename: tollbridge-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tollbridge.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 03:08:14 2027 GMT\n  hsts: null\n- host: api.tollbridge.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:45:27 2027 GMT\n  hsts: null\ndomains:\n- domain: tollbridge.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tollbridge-app/security/tollbridge-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cryptocurrency
- Probabilities
- Data
- Analytics
---
