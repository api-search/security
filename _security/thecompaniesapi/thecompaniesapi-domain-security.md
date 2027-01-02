---
api_specs:
- filename: thecompaniesapi-actions-api-openapi.yml
  format: yaml
  label: The Companies API Actions API
  slug: thecompaniesapi-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-actions-api-openapi.yml
- filename: thecompaniesapi-analytics-api-openapi.yml
  format: yaml
  label: The Companies API Analytics API
  slug: thecompaniesapi-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-analytics-api-openapi.yml
- filename: thecompaniesapi-companies-api-openapi.yml
  format: yaml
  label: The Companies API Companies API
  slug: thecompaniesapi-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-companies-api-openapi.yml
- filename: thecompaniesapi-industries-api-openapi.yml
  format: yaml
  label: The Companies API Industries API
  slug: thecompaniesapi-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-industries-api-openapi.yml
- filename: thecompaniesapi-job-titles-api-openapi.yml
  format: yaml
  label: The Companies API Job Titles API
  slug: thecompaniesapi-job-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-job-titles-api-openapi.yml
- filename: thecompaniesapi-lists-api-openapi.yml
  format: yaml
  label: The Companies API Lists API
  slug: thecompaniesapi-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-lists-api-openapi.yml
- filename: thecompaniesapi-locations-api-openapi.yml
  format: yaml
  label: The Companies API Locations API
  slug: thecompaniesapi-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-locations-api-openapi.yml
- filename: thecompaniesapi-prompts-api-openapi.yml
  format: yaml
  label: The Companies API Prompts API
  slug: thecompaniesapi-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-prompts-api-openapi.yml
- filename: thecompaniesapi-teams-api-openapi.yml
  format: yaml
  label: The Companies API Teams API
  slug: thecompaniesapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-teams-api-openapi.yml
- filename: thecompaniesapi-technologies-api-openapi.yml
  format: yaml
  label: The Companies API Technologies API
  slug: thecompaniesapi-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-technologies-api-openapi.yml
- filename: thecompaniesapi-users-api-openapi.yml
  format: yaml
  label: The Companies API Users API
  slug: thecompaniesapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-users-api-openapi.yml
- filename: thecompaniesapi-utilities-api-openapi.yml
  format: yaml
  label: The Companies API Utilities API
  slug: thecompaniesapi-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecompaniesapi/openapi/thecompaniesapi-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thecompaniesapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 11:55:00 2027 GMT
  host: www.thecompaniesapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 11:55:00 2027 GMT
  host: api.thecompaniesapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Companies API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Companies API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Companies API
provider_slug: thecompaniesapi
slug: thecompaniesapi-domain-security
source_filename: thecompaniesapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thecompaniesapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:55:00 2027 GMT\n  hsts: false\n- host: api.thecompaniesapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:55:00 2027 GMT\n  hsts: false\ndomains:\n- domain: thecompaniesapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thecompaniesapi/security/thecompaniesapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company Data
- Data Enrichment
- Firmographics
- Web Intelligence
- B2B Data
- Reference Data
- Company Search
---
