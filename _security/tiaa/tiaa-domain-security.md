---
api_specs:
- filename: tiaa-accounts-api-openapi.yml
  format: yaml
  label: TIAA Accounts API
  slug: tiaa-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-accounts-api-openapi.yml
- filename: tiaa-contributions-api-openapi.yml
  format: yaml
  label: TIAA Contributions API
  slug: tiaa-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-contributions-api-openapi.yml
- filename: tiaa-customer-api-openapi.yml
  format: yaml
  label: TIAA Customer API
  slug: tiaa-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-customer-api-openapi.yml
- filename: tiaa-investments-api-openapi.yml
  format: yaml
  label: TIAA Investments API
  slug: tiaa-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-investments-api-openapi.yml
- filename: tiaa-participants-api-openapi.yml
  format: yaml
  label: TIAA Participants API
  slug: tiaa-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-participants-api-openapi.yml
- filename: tiaa-plans-api-openapi.yml
  format: yaml
  label: TIAA Plans API
  slug: tiaa-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-plans-api-openapi.yml
- filename: tiaa-projections-api-openapi.yml
  format: yaml
  label: TIAA Projections API
  slug: tiaa-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-projections-api-openapi.yml
- filename: tiaa-tax-api-openapi.yml
  format: yaml
  label: TIAA Tax API
  slug: tiaa-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-tax-api-openapi.yml
- filename: tiaa-transactions-api-openapi.yml
  format: yaml
  label: TIAA Transactions API
  slug: tiaa-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiaa/openapi/tiaa-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiaa.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: developer.tiaa.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.tiaa.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: api.tiaa.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TIAA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TIAA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TIAA
provider_slug: tiaa
slug: tiaa-domain-security
source_filename: tiaa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.tiaa.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\n- host: www.tiaa.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.tiaa.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tiaa.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiaa/security/tiaa-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Financial Data
- Fintech
- Insurance
- Investment Management
- Retirement
- Wealth Management
- Fortune 100
---
