---
api_specs:
- filename: malibou-absences-api-openapi.yml
  format: yaml
  label: malibou Absences API
  slug: malibou-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-absences-api-openapi.yml
- filename: malibou-collaborators-api-openapi.yml
  format: yaml
  label: malibou Collaborators API
  slug: malibou-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-collaborators-api-openapi.yml
- filename: malibou-contracts-api-openapi.yml
  format: yaml
  label: malibou Contracts API
  slug: malibou-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-contracts-api-openapi.yml
- filename: malibou-reports-api-openapi.yml
  format: yaml
  label: malibou Reports API
  slug: malibou-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-reports-api-openapi.yml
- filename: malibou-work-locations-api-openapi.yml
  format: yaml
  label: malibou Work Locations API
  slug: malibou-work-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-work-locations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: malibou.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 03:38:50 2027 GMT
  host: www.malibou.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: malibou Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for malibou, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: malibou
provider_slug: malibou
slug: malibou-domain-security
source_filename: malibou-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.malibou.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:38:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: malibou.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/malibou/security/malibou-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Payroll
- Software-as-a-Service
- French
- Company
---
