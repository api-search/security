---
api_specs:
- filename: ease-incidents-api-openapi.yml
  format: yaml
  label: Ease Incidents API
  slug: ease-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ease/openapi/ease-incidents-api-openapi.yml
- filename: ease-maintenance-api-openapi.yml
  format: yaml
  label: Ease Maintenance API
  slug: ease-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ease/openapi/ease-maintenance-api-openapi.yml
- filename: ease-status-api-openapi.yml
  format: yaml
  label: Ease Status API
  slug: ease-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ease/openapi/ease-status-api-openapi.yml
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
  domain: ease.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
hosts:
- cert_expires: Feb  9 05:02:48 2027 GMT
  host: www.ease.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 06:15:25 2027 GMT
  host: status.ease.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ease Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ease, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ease
provider_slug: ease
slug: ease-domain-security
source_filename: ease-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ease.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:02:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: status.ease.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:15:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ease.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ease/security/ease-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United States
- Employee Benefits
- Benefits Administration
- Group Benefits
- Health Insurance
- Insurtech
- Brokerage
- Enrollment
- EDI
- Payroll
- Human Resources
- Marketplace
- Status
---
