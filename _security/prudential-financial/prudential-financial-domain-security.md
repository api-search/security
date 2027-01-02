---
api_specs:
- filename: prudential-financial-accounts-api-openapi.yml
  format: yaml
  label: Prudential Financial Accounts API
  slug: prudential-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prudential-financial/openapi/prudential-financial-accounts-api-openapi.yml
- filename: prudential-financial-retirement-api-openapi.yml
  format: yaml
  label: Prudential Financial Retirement API
  slug: prudential-financial-retirement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prudential-financial/openapi/prudential-financial-retirement-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issuewild "globalsign.com"
  - 0 issuevmc "digicert.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prudential.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Dec 22 23:59:59 2026 GMT
  host: www.prudential.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 22:55:27 2027 GMT
  host: developers.prudential.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:35:51 2027 GMT
  host: developer.apis.prudential.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prudential Financial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prudential Financial, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prudential Financial
provider_slug: prudential-financial
slug: prudential-financial-domain-security
source_filename: prudential-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prudential.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.prudential.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:55:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.apis.prudential.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:35:51 2027 GMT\n  hsts: null\ndomains:\n- domain: prudential.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuevmc \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prudential-financial/security/prudential-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Annuities
- Financial Services
- Insurance
- Retirement
- Fortune 100
---
