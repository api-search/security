---
api_specs:
- filename: justworks-members-api-openapi.yml
  format: yaml
  label: Justworks Members API
  slug: justworks-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-members-api-openapi.yml
- filename: justworks-company-api-openapi.yml
  format: yaml
  label: Justworks Company API
  slug: justworks-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-company-api-openapi.yml
- filename: justworks-deductions-api-openapi.yml
  format: yaml
  label: Justworks Deductions API
  slug: justworks-deductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-deductions-api-openapi.yml
- filename: justworks-webhooks-api-openapi.yml
  format: yaml
  label: Justworks Webhooks API
  slug: justworks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-webhooks-api-openapi.yml
- filename: justworks-deduction-types-api-openapi.yml
  format: yaml
  label: Justworks Deduction Types API
  slug: justworks-deduction-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-deduction-types-api-openapi.yml
- filename: justworks-payrolls-api-openapi.yml
  format: yaml
  label: Justworks Payrolls API
  slug: justworks-payrolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-payrolls-api-openapi.yml
- filename: justworks-paystubs-api-openapi.yml
  format: yaml
  label: Justworks Paystubs API
  slug: justworks-paystubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-paystubs-api-openapi.yml
- filename: justworks-time-off-balances-api-openapi.yml
  format: yaml
  label: Justworks Time Off Balances API
  slug: justworks-time-off-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-time-off-balances-api-openapi.yml
- filename: justworks-time-off-policies-api-openapi.yml
  format: yaml
  label: Justworks Time Off Policies API
  slug: justworks-time-off-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-time-off-policies-api-openapi.yml
- filename: justworks-time-off-requests-api-openapi.yml
  format: yaml
  label: Justworks Time Off Requests API
  slug: justworks-time-off-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-time-off-requests-api-openapi.yml
- filename: justworks-oauth-api-openapi.yml
  format: yaml
  label: Justworks O Auth API
  slug: justworks-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justworks/openapi/justworks-oauth-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "trust-provider.com"
  - 0 issue "usertrust.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: justworks.com
  spf: true
hosts:
- cert_expires: Feb 18 11:23:52 2027 GMT
  host: www.justworks.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 22:59:14 2027 GMT
  host: public-api.justworks.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Justworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Justworks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Justworks
provider_slug: justworks
slug: justworks-domain-security
source_filename: justworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.justworks.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:23:52 2027 GMT\n  hsts: false\n- host: public-api.justworks.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:59:14 2027 GMT\n  hsts: null\ndomains:\n- domain: justworks.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"trust-provider.com\"\n  - 0 issue \"usertrust.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justworks/security/justworks-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PEO
- Payroll
- Human Resources
- Benefits
- Health Insurance
- 401k
- Time Off
- Compliance
- Small Business
- Employer of Record
- HRIS
- Employee Benefits
---
