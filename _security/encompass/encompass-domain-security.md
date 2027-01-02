---
api_specs:
- filename: encompass-authentication-api-openapi.yml
  format: yaml
  label: Encompass Authentication API
  slug: encompass-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-authentication-api-openapi.yml
- filename: encompass-borrower-pairs-api-openapi.yml
  format: yaml
  label: Encompass Borrower Pairs API
  slug: encompass-borrower-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-borrower-pairs-api-openapi.yml
- filename: encompass-conditions-api-openapi.yml
  format: yaml
  label: Encompass Conditions API
  slug: encompass-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-conditions-api-openapi.yml
- filename: encompass-contacts-api-openapi.yml
  format: yaml
  label: Encompass Contacts API
  slug: encompass-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-contacts-api-openapi.yml
- filename: encompass-efolder-api-openapi.yml
  format: yaml
  label: Encompass eFolder API
  slug: encompass-efolder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-efolder-api-openapi.yml
- filename: encompass-loan-management-api-openapi.yml
  format: yaml
  label: Encompass Loan Management API
  slug: encompass-loan-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-loan-management-api-openapi.yml
- filename: encompass-loan-pipeline-api-openapi.yml
  format: yaml
  label: Encompass Loan Pipeline API
  slug: encompass-loan-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-loan-pipeline-api-openapi.yml
- filename: encompass-milestones-api-openapi.yml
  format: yaml
  label: Encompass Milestones API
  slug: encompass-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-milestones-api-openapi.yml
- filename: encompass-users-api-openapi.yml
  format: yaml
  label: Encompass Users API
  slug: encompass-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-users-api-openapi.yml
- filename: encompass-webhooks-api-openapi.yml
  format: yaml
  label: Encompass Webhooks API
  slug: encompass-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/encompass/openapi/encompass-webhooks-api-openapi.yml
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
  domain: icemortgagetechnology.com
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
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elliemae.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.icemortgagetechnology.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:15:14 2027 GMT
  host: developer.icemortgagetechnology.com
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
- cert_expires: Jun  7 06:03:17 2027 GMT
  host: api.elliemae.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Encompass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Encompass, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Encompass
provider_slug: encompass
slug: encompass-domain-security
source_filename: encompass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.icemortgagetechnology.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: developer.icemortgagetechnology.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:15:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.elliemae.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  7 06:03:17 2027 GMT\n  hsts: null\ndomains:\n- domain: icemortgagetechnology.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: elliemae.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - microsoft\n  - miro\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/encompass/security/encompass-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mortgage
- Loan Origination
- LOS
- Fintech
- ICE Mortgage Technology
- Ellie Mae
- Lending
---
