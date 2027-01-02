---
api_specs:
- filename: cbre-real-estate-api-openapi.yml
  format: yaml
  label: CBRE Real Estate API
  slug: cbre-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbre/openapi/cbre-real-estate-api-openapi.yml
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
  domain: cbre.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - miro
  - notion
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.cbre.com
  hsts: true
  hsts_max_age: 10368000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.cbre.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  5 07:35:31 2027 GMT
  host: api.cbre.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CBRE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CBRE, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CBRE
provider_slug: cbre
slug: cbre-domain-security
source_filename: cbre-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cbre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10368000\n- host: developer.cbre.com\n  https_record:\n    present: false\n  https: false\n- host: api.cbre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:35:31 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: cbre.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cbre/security/cbre-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Commercial Real Estate
- Facilities Management
- Fortune 500
- Investment Management
- Property Management
- Real Estate
- Valuation
---
