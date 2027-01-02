---
api_specs:
- filename: awin-affiliate-accounts-api-openapi.yml
  format: yaml
  label: Awin Accounts API
  slug: awin-affiliate-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awin-affiliate/openapi/awin-affiliate-accounts-api-openapi.yml
- filename: awin-affiliate-commission-groups-api-openapi.yml
  format: yaml
  label: Awin Commission Groups API
  slug: awin-affiliate-commission-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awin-affiliate/openapi/awin-affiliate-commission-groups-api-openapi.yml
- filename: awin-affiliate-programmes-api-openapi.yml
  format: yaml
  label: Awin Programmes API
  slug: awin-affiliate-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awin-affiliate/openapi/awin-affiliate-programmes-api-openapi.yml
- filename: awin-affiliate-reports-api-openapi.yml
  format: yaml
  label: Awin Reports API
  slug: awin-affiliate-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awin-affiliate/openapi/awin-affiliate-reports-api-openapi.yml
- filename: awin-affiliate-transactions-api-openapi.yml
  format: yaml
  label: Awin Transactions API
  slug: awin-affiliate-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awin-affiliate/openapi/awin-affiliate-transactions-api-openapi.yml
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
  domain: awin.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
  - twilio
hosts:
- cert_expires: Mar 10 10:03:37 2027 GMT
  host: www.awin.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:56:26 2027 GMT
  host: help.awin.com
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
- cert_expires: Mar 10 10:03:37 2027 GMT
  host: api.awin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Awin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Awin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Awin
provider_slug: awin-affiliate
slug: awin-affiliate-domain-security
source_filename: awin-affiliate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:03:37 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: help.awin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:56:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.awin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:03:37 2027 GMT\n  hsts: null\ndomains:\n- domain: awin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awin-affiliate/security/awin-affiliate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliate Marketing
- Advertising
- Publishers
- Advertisers
- Transaction
- Reporting
- Commissions
- Performance Marketing
---
