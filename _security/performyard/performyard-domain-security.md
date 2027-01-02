---
api_specs:
- filename: performyard-auth-api-openapi.yml
  format: yaml
  label: Performyard Auth API
  slug: performyard-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-auth-api-openapi.yml
- filename: performyard-companies-api-openapi.yml
  format: yaml
  label: Performyard Companies API
  slug: performyard-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-companies-api-openapi.yml
- filename: performyard-compensation-api-openapi.yml
  format: yaml
  label: Performyard Compensation API
  slug: performyard-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-compensation-api-openapi.yml
- filename: performyard-employees-api-openapi.yml
  format: yaml
  label: Performyard Employees API
  slug: performyard-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-employees-api-openapi.yml
- filename: performyard-goals-api-openapi.yml
  format: yaml
  label: Performyard Goals API
  slug: performyard-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-goals-api-openapi.yml
- filename: performyard-health-api-openapi.yml
  format: yaml
  label: Performyard Health API
  slug: performyard-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-health-api-openapi.yml
- filename: performyard-reporting-api-openapi.yml
  format: yaml
  label: Performyard Reporting API
  slug: performyard-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reporting-api-openapi.yml
- filename: performyard-review-cycles-api-openapi.yml
  format: yaml
  label: Performyard Review Cycles API
  slug: performyard-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-cycles-api-openapi.yml
- filename: performyard-review-templates-api-openapi.yml
  format: yaml
  label: Performyard Review Templates API
  slug: performyard-review-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-templates-api-openapi.yml
- filename: performyard-reviews-api-openapi.yml
  format: yaml
  label: Performyard Reviews API
  slug: performyard-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reviews-api-openapi.yml
- filename: performyard-roles-api-openapi.yml
  format: yaml
  label: Performyard Roles API
  slug: performyard-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-roles-api-openapi.yml
- filename: performyard-swagger-api-openapi.yml
  format: yaml
  label: Performyard Swagger API
  slug: performyard-swagger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-swagger-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: performyard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 02:07:17 2027 GMT
  host: www.performyard.com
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
name: Performyard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Performyard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Performyard
provider_slug: performyard
slug: performyard-domain-security
source_filename: performyard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.performyard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:07:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: performyard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/performyard/security/performyard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Performance Management
- Artificial Intelligence
- Software-as-a-Service
- Employee Engagement
- Company
---
