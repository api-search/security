---
api_specs:
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Verifier API
  slug: verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Validator API
  slug: validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
- filename: accountchek-com-openapi-generated.yml
  format: yaml
  label: AccountChek Verifier REST API v1
  slug: verifier-api-v1
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountchek-com/openapi/_ae-authored/accountchek-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accountchek.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 25 06:31:46 2027 GMT
  host: accountchek.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AccountChek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccountChek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AccountChek
provider_slug: accountchek-com
slug: accountchek-com-domain-security
source_filename: accountchek-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: accountchek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:31:46 2027 GMT\n  hsts: null\ndomains:\n- domain: accountchek.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accountchek-com/security/accountchek-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Mortgage
- Verification of Assets
- Income Verification
- Employment Verification
- Lending
- Financial Services
---
