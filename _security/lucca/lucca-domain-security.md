---
api_specs:
- filename: lucca-employee-attributes-api-openapi.yml
  format: yaml
  label: Lucca Employee Attributes API
  slug: lucca-employee-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-employee-attributes-api-openapi.yml
- filename: lucca-employee-job-qualifications-api-openapi.yml
  format: yaml
  label: Lucca Employee Job Qualifications API
  slug: lucca-employee-job-qualifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-employee-job-qualifications-api-openapi.yml
- filename: lucca-employee-occupation-categories-api-openapi.yml
  format: yaml
  label: Lucca Employee Occupation Categories API
  slug: lucca-employee-occupation-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-employee-occupation-categories-api-openapi.yml
- filename: lucca-employees-api-openapi.yml
  format: yaml
  label: Lucca Employees API
  slug: lucca-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-employees-api-openapi.yml
- filename: lucca-employments-api-openapi.yml
  format: yaml
  label: Lucca Employments API
  slug: lucca-employments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-employments-api-openapi.yml
- filename: lucca-events-api-openapi.yml
  format: yaml
  label: Lucca Events API
  slug: lucca-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-events-api-openapi.yml
- filename: lucca-files-api-openapi.yml
  format: yaml
  label: Lucca Files API
  slug: lucca-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-files-api-openapi.yml
- filename: lucca-organization-api-openapi.yml
  format: yaml
  label: Lucca Organization API
  slug: lucca-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-organization-api-openapi.yml
- filename: lucca-taxonomies-api-openapi.yml
  format: yaml
  label: Lucca Taxonomies API
  slug: lucca-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-taxonomies-api-openapi.yml
- filename: lucca-webhooks-api-openapi.yml
  format: yaml
  label: Lucca Webhooks API
  slug: lucca-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-webhooks-api-openapi.yml
- filename: lucca-working-time-arrangements-api-openapi.yml
  format: yaml
  label: Lucca Working Time Arrangements API
  slug: lucca-working-time-arrangements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucca/openapi/lucca-working-time-arrangements-api-openapi.yml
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
  domain: lucca.fr
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: luccasoftware.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 05:29:22 2027 GMT
  host: www.lucca.fr
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 15:30:58 2027 GMT
  host: developers.luccasoftware.com
  hsts: true
  hsts_max_age: 63072000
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
name: Lucca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lucca, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lucca
provider_slug: lucca
slug: lucca-domain-security
source_filename: lucca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lucca.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:29:22 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developers.luccasoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:30:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lucca.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: luccasoftware.com\n  dnssec: true\n  dnssec_validated:\
  \ true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucca/security/lucca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Human Resources
- Software-as-a-Service
- Payroll
- Talent Management
---
