---
api_specs:
- filename: findigs-applications-api-openapi.yml
  format: yaml
  label: Findigs Applications API
  slug: findigs-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-applications-api-openapi.yml
- filename: findigs-groups-api-openapi.yml
  format: yaml
  label: Findigs Groups API
  slug: findigs-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-groups-api-openapi.yml
- filename: findigs-listings-api-openapi.yml
  format: yaml
  label: Findigs Listings API
  slug: findigs-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-listings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:security@findigs.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: findigs.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - notion
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getfindigs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.findigs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:28:15 2027 GMT
  host: docs.getfindigs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: api.client.findigs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Findigs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Findigs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Findigs
provider_slug: findigs
slug: findigs-domain-security
source_filename: findigs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.findigs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.getfindigs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:28:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.client.findigs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: findigs.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:security@findigs.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n \
  \ - notion\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getfindigs.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findigs/security/findigs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rental Screening
- Tenant Screening
- Resident Screening
- Rental Application
- Underwriting
- Decisioning
- Identity Verification
- Income Verification
- Credit Check
- Background Checks
- Fraud Prevention
- Property Management
- Real Estate
- PropTech
- FCRA
- Fair Housing
- Webhook
---
