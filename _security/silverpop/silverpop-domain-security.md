---
api_specs:
- filename: silverpop-authentication-api-openapi.yml
  format: yaml
  label: Silverpop Authentication API
  slug: silverpop-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-authentication-api-openapi.yml
- filename: silverpop-campaigns-api-openapi.yml
  format: yaml
  label: Silverpop Campaigns API
  slug: silverpop-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-campaigns-api-openapi.yml
- filename: silverpop-contacts-api-openapi.yml
  format: yaml
  label: Silverpop Contacts API
  slug: silverpop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-contacts-api-openapi.yml
- filename: silverpop-programs-api-openapi.yml
  format: yaml
  label: Silverpop Programs API
  slug: silverpop-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-programs-api-openapi.yml
- filename: silverpop-reports-api-openapi.yml
  format: yaml
  label: Silverpop Reports API
  slug: silverpop-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-reports-api-openapi.yml
- filename: silverpop-transactional-api-openapi.yml
  format: yaml
  label: Silverpop Transactional API
  slug: silverpop-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silverpop/openapi/silverpop-transactional-api-openapi.yml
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
  domain: goacoustic.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 03:04:44 2027 GMT
  host: developer.goacoustic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api-campaign-us-1.goacoustic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api-campaign-eu-1.goacoustic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Silverpop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Silverpop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Silverpop
provider_slug: silverpop
slug: silverpop-domain-security
source_filename: silverpop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.goacoustic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 03:04:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-campaign-us-1.goacoustic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\n- host: api-campaign-eu-1.goacoustic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: goacoustic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/silverpop/security/silverpop-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Email Marketing
- Marketing Automation
- Campaign Management
- Digital Marketing
- Transactional Email
- SMS
- Customer Data
- Contact Management
- Mobile Push
- Marketing Analytics
---
