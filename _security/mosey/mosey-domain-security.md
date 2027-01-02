---
api_specs:
- filename: mosey-accounts-api-openapi.yml
  format: yaml
  label: Mosey Accounts API
  slug: mosey-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-accounts-api-openapi.yml
- filename: mosey-agency-accounts-api-openapi.yml
  format: yaml
  label: Mosey Agency Accounts API
  slug: mosey-agency-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-agency-accounts-api-openapi.yml
- filename: mosey-auth-api-openapi.yml
  format: yaml
  label: Mosey Auth API
  slug: mosey-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-auth-api-openapi.yml
- filename: mosey-documents-api-openapi.yml
  format: yaml
  label: Mosey Documents API
  slug: mosey-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-documents-api-openapi.yml
- filename: mosey-handbook-api-openapi.yml
  format: yaml
  label: Mosey Handbook API
  slug: mosey-handbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-handbook-api-openapi.yml
- filename: mosey-legal-entity-api-openapi.yml
  format: yaml
  label: Mosey Legal Entity API
  slug: mosey-legal-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-legal-entity-api-openapi.yml
- filename: mosey-locations-api-openapi.yml
  format: yaml
  label: Mosey Locations API
  slug: mosey-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-locations-api-openapi.yml
- filename: mosey-logins-api-openapi.yml
  format: yaml
  label: Mosey Logins API
  slug: mosey-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-logins-api-openapi.yml
- filename: mosey-mail-api-openapi.yml
  format: yaml
  label: Mosey Mail API
  slug: mosey-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-mail-api-openapi.yml
- filename: mosey-regions-api-openapi.yml
  format: yaml
  label: Mosey Regions API
  slug: mosey-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-regions-api-openapi.yml
- filename: mosey-signup-api-openapi.yml
  format: yaml
  label: Mosey Signup API
  slug: mosey-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-signup-api-openapi.yml
- filename: mosey-tasks-api-openapi.yml
  format: yaml
  label: Mosey Tasks API
  slug: mosey-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosey/openapi/mosey-tasks-api-openapi.yml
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
  domain: mosey.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Mar 11 07:52:07 2027 GMT
  host: www.mosey.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: docs.mosey.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- host: api.mosey.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mosey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mosey, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mosey
provider_slug: mosey
slug: mosey-domain-security
source_filename: mosey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mosey.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 07:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mosey.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: api.mosey.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mosey.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mosey/security/mosey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- RegTech
- State Compliance
- Tax
- Payroll
- Human Resources
- Business Operations
---
