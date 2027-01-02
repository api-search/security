---
api_specs:
- filename: breeze-chms-account-api-openapi.yml
  format: yaml
  label: Breeze ChMS Account API
  slug: breeze-chms-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-account-api-openapi.yml
- filename: breeze-chms-attendance-api-openapi.yml
  format: yaml
  label: Breeze ChMS Attendance API
  slug: breeze-chms-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-attendance-api-openapi.yml
- filename: breeze-chms-events-api-openapi.yml
  format: yaml
  label: Breeze ChMS Events API
  slug: breeze-chms-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-events-api-openapi.yml
- filename: breeze-chms-forms-api-openapi.yml
  format: yaml
  label: Breeze ChMS Forms API
  slug: breeze-chms-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-forms-api-openapi.yml
- filename: breeze-chms-funds-api-openapi.yml
  format: yaml
  label: Breeze ChMS Funds API
  slug: breeze-chms-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-funds-api-openapi.yml
- filename: breeze-chms-giving-api-openapi.yml
  format: yaml
  label: Breeze ChMS Giving API
  slug: breeze-chms-giving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-giving-api-openapi.yml
- filename: breeze-chms-people-api-openapi.yml
  format: yaml
  label: Breeze ChMS People API
  slug: breeze-chms-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-people-api-openapi.yml
- filename: breeze-chms-pledges-api-openapi.yml
  format: yaml
  label: Breeze ChMS Pledges API
  slug: breeze-chms-pledges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-pledges-api-openapi.yml
- filename: breeze-chms-tags-api-openapi.yml
  format: yaml
  label: Breeze ChMS Tags API
  slug: breeze-chms-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-tags-api-openapi.yml
- filename: breeze-chms-volunteers-api-openapi.yml
  format: yaml
  label: Breeze ChMS Volunteers API
  slug: breeze-chms-volunteers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breeze-chms/openapi/breeze-chms-volunteers-api-openapi.yml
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
  domain: breezechms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - slack
hosts:
- cert_expires: Jan 26 18:26:23 2027 GMT
  host: www.breezechms.com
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
- cert_expires: May 11 23:59:59 2027 GMT
  host: app.breezechms.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Breeze ChMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breeze ChMS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Breeze ChMS
provider_slug: breeze-chms
slug: breeze-chms-domain-security
source_filename: breeze-chms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breezechms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:26:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.breezechms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: breezechms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breeze-chms/security/breeze-chms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Church Management
- ChMS
- Non-Profit
- Giving
- Membership
- Event
- Faith
---
