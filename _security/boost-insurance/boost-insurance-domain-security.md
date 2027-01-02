---
api_specs:
- filename: boost-insurance-authentication-api-openapi.yml
  format: yaml
  label: Boost Insurance Authentication API
  slug: boost-insurance-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost-insurance/openapi/boost-insurance-authentication-api-openapi.yml
- filename: boost-insurance-claims-api-openapi.yml
  format: yaml
  label: Boost Insurance Claims API
  slug: boost-insurance-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost-insurance/openapi/boost-insurance-claims-api-openapi.yml
- filename: boost-insurance-policies-api-openapi.yml
  format: yaml
  label: Boost Insurance Policies API
  slug: boost-insurance-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost-insurance/openapi/boost-insurance-policies-api-openapi.yml
- filename: boost-insurance-quotes-api-openapi.yml
  format: yaml
  label: Boost Insurance Quotes API
  slug: boost-insurance-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boost-insurance/openapi/boost-insurance-quotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boostinsurance.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: insurtech.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 13:50:28 2027 GMT
  host: www.boostinsurance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 09:15:24 2027 GMT
  host: learn.boostinsurance.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.insurtech.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Boost Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boost Insurance, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Boost Insurance
provider_slug: boost-insurance
slug: boost-insurance-domain-security
source_filename: boost-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.boostinsurance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:50:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.boostinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:15:24 2027 GMT\n  hsts: false\n- host: api.insurtech.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: boostinsurance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: insurtech.dev\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boost-insurance/security/boost-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Embedded Insurance
- Insurance As A Service
- Policy Administration
- Claims
---
