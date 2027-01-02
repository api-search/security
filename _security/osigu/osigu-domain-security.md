---
api_specs:
- filename: osigu-account-receivables-api-openapi.yml
  format: yaml
  label: Osigu Account Receivables API
  slug: osigu-account-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-account-receivables-api-openapi.yml
- filename: osigu-accounts-receivable-api-openapi.yml
  format: yaml
  label: Osigu Accounts Receivable API
  slug: osigu-accounts-receivable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-accounts-receivable-api-openapi.yml
- filename: osigu-arc-api-openapi.yml
  format: yaml
  label: Osigu Arc API
  slug: osigu-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-arc-api-openapi.yml
- filename: osigu-cashout-requests-api-openapi.yml
  format: yaml
  label: Osigu Cashout Requests API
  slug: osigu-cashout-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-cashout-requests-api-openapi.yml
- filename: osigu-charges-api-openapi.yml
  format: yaml
  label: Osigu Charges API
  slug: osigu-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-charges-api-openapi.yml
- filename: osigu-claims-api-openapi.yml
  format: yaml
  label: Osigu Claims API
  slug: osigu-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-claims-api-openapi.yml
- filename: osigu-countries-api-openapi.yml
  format: yaml
  label: Osigu Countries API
  slug: osigu-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-countries-api-openapi.yml
- filename: osigu-documents-api-openapi.yml
  format: yaml
  label: Osigu Documents API
  slug: osigu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-documents-api-openapi.yml
- filename: osigu-drugs-interactions-api-openapi.yml
  format: yaml
  label: Osigu Drugs Interactions API
  slug: osigu-drugs-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-drugs-interactions-api-openapi.yml
- filename: osigu-ehr-api-openapi.yml
  format: yaml
  label: Osigu Ehr API
  slug: osigu-ehr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-ehr-api-openapi.yml
- filename: osigu-oauth-api-openapi.yml
  format: yaml
  label: Osigu OAuth API
  slug: osigu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-oauth-api-openapi.yml
- filename: osigu-providers-api-openapi.yml
  format: yaml
  label: Osigu Providers API
  slug: osigu-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-providers-api-openapi.yml
- filename: osigu-registration-requests-api-openapi.yml
  format: yaml
  label: Osigu Registration Requests API
  slug: osigu-registration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-registration-requests-api-openapi.yml
- filename: osigu-settlements-api-openapi.yml
  format: yaml
  label: Osigu Settlements API
  slug: osigu-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-settlements-api-openapi.yml
- filename: osigu-sponsors-api-openapi.yml
  format: yaml
  label: Osigu Sponsors API
  slug: osigu-sponsors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-sponsors-api-openapi.yml
- filename: osigu-support-files-api-openapi.yml
  format: yaml
  label: Osigu Support Files API
  slug: osigu-support-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osigu/openapi/osigu-support-files-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: osigu.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - twilio
hosts:
- cert_expires: Feb 10 04:05:09 2027 GMT
  host: osigu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Osigu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Osigu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Osigu
provider_slug: osigu
slug: osigu-domain-security
source_filename: osigu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: osigu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:05:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: osigu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osigu/security/osigu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Artificial Intelligence
- Revenue Cycle
- Claims Management
---
