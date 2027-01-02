---
api_specs:
- filename: walgreens-appointments-api-openapi.yml
  format: yaml
  label: Walgreens Appointments API
  slug: walgreens-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-appointments-api-openapi.yml
- filename: walgreens-eligibility-api-openapi.yml
  format: yaml
  label: Walgreens Eligibility API
  slug: walgreens-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-eligibility-api-openapi.yml
- filename: walgreens-patients-api-openapi.yml
  format: yaml
  label: Walgreens Patients API
  slug: walgreens-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-patients-api-openapi.yml
- filename: walgreens-refills-api-openapi.yml
  format: yaml
  label: Walgreens Refills API
  slug: walgreens-refills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-refills-api-openapi.yml
- filename: walgreens-stores-api-openapi.yml
  format: yaml
  label: Walgreens Stores API
  slug: walgreens-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-stores-api-openapi.yml
- filename: walgreens-transfers-api-openapi.yml
  format: yaml
  label: Walgreens Transfers API
  slug: walgreens-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walgreens/openapi/walgreens-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: walgreens.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - slack
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.walgreens.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: developer.walgreens.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: services.walgreens.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Walgreens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Walgreens, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Walgreens
provider_slug: walgreens
slug: walgreens-domain-security
source_filename: walgreens-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.walgreens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.walgreens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: services.walgreens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: walgreens.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walgreens/security/walgreens-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pharmacy
- Healthcare
- Retail
- Prescriptions
- Vaccines
- Fortune 100
---
