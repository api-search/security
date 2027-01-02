---
api_specs:
- filename: prelim-application-files-api-openapi.yml
  format: yaml
  label: Prelim Application Files API
  slug: prelim-application-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-application-files-api-openapi.yml
- filename: prelim-applications-api-openapi.yml
  format: yaml
  label: Prelim Applications API
  slug: prelim-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-applications-api-openapi.yml
- filename: prelim-forms-api-openapi.yml
  format: yaml
  label: Prelim Forms API
  slug: prelim-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-forms-api-openapi.yml
- filename: prelim-internal-users-api-openapi.yml
  format: yaml
  label: Prelim Internal Users API
  slug: prelim-internal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-internal-users-api-openapi.yml
- filename: prelim-policies-api-openapi.yml
  format: yaml
  label: Prelim Policies API
  slug: prelim-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-policies-api-openapi.yml
- filename: prelim-roles-api-openapi.yml
  format: yaml
  label: Prelim Roles API
  slug: prelim-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-roles-api-openapi.yml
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
  domain: prelim.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - notion
hosts:
- cert_expires: Feb 19 08:44:28 2027 GMT
  host: prelim.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prelim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prelim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prelim
provider_slug: prelim
slug: prelim-domain-security
source_filename: prelim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prelim.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:44:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prelim.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prelim/security/prelim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Account Opening
- Customer Onboarding
- Financial Services
- Fintech
- Loan Origination
---
