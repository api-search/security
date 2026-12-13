---
api_specs:
- filename: nmbrs-absences-api-openapi.yml
  format: yaml
  label: Nmbrs Absences API
  slug: nmbrs-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-absences-api-openapi.yml
- filename: nmbrs-companies-api-openapi.yml
  format: yaml
  label: Nmbrs Companies API
  slug: nmbrs-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-companies-api-openapi.yml
- filename: nmbrs-employees-api-openapi.yml
  format: yaml
  label: Nmbrs Employees API
  slug: nmbrs-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-employees-api-openapi.yml
- filename: nmbrs-employments-api-openapi.yml
  format: yaml
  label: Nmbrs Employments API
  slug: nmbrs-employments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-employments-api-openapi.yml
- filename: nmbrs-salaries-api-openapi.yml
  format: yaml
  label: Nmbrs Salaries API
  slug: nmbrs-salaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-salaries-api-openapi.yml
- filename: nmbrs-wage-components-api-openapi.yml
  format: yaml
  label: Nmbrs Wage Components API
  slug: nmbrs-wage-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-wage-components-api-openapi.yml
- filename: nmbrs-pay-runs-api-openapi.yml
  format: yaml
  label: Nmbrs Pay Runs API
  slug: nmbrs-pay-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-pay-runs-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: nmbrs.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: nmbrs.nl
  spf: true
hosts:
- cert_expires: Jan 27 21:27:58 2027 GMT
  host: www.nmbrs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  9 14:28:59 2027 GMT
  host: api.nmbrs.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: developer.nmbrs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nmbrs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nmbrs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nmbrs
provider_slug: nmbrs
slug: nmbrs-domain-security
source_filename: nmbrs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nmbrs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:27:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nmbrs.nl\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  9 14:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.nmbrs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nmbrs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: nmbrs.nl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nmbrs/security/nmbrs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Payroll
- Employee Management
- Absence Management
- Netherlands
- Sweden
- SOAP
- REST
---
