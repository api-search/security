---
api_specs:
- filename: infinite-giving-campaign-designations-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaign Designations API
  slug: infinite-giving-campaign-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaign-designations-api-openapi.yml
- filename: infinite-giving-campaigns-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaigns API
  slug: infinite-giving-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaigns-api-openapi.yml
- filename: infinite-giving-donations-api-openapi.yml
  format: yaml
  label: Infinite Giving Donations API
  slug: infinite-giving-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-donations-api-openapi.yml
- filename: infinite-giving-organizations-api-openapi.yml
  format: yaml
  label: Infinite Giving Organizations API
  slug: infinite-giving-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-organizations-api-openapi.yml
- filename: infinite-giving-users-api-openapi.yml
  format: yaml
  label: Infinite Giving Users API
  slug: infinite-giving-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: infinitegiving.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - stripe
  - twilio
hosts:
- cert_expires: Feb 10 04:20:24 2027 GMT
  host: infinitegiving.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:04:14 2027 GMT
  host: www.infinitegiving.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infinite Giving Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinite Giving, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Infinite Giving
provider_slug: infinite-giving
slug: infinite-giving-domain-security
source_filename: infinite-giving-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infinitegiving.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.infinitegiving.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:04:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infinitegiving.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinite-giving/security/infinite-giving-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Non-Profit
- Fintech
- Donations
- Financial Management
---
