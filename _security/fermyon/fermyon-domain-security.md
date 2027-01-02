---
api_specs:
- filename: fermyon-accounts-api-openapi.yml
  format: yaml
  label: Fermyon Accounts API
  slug: fermyon-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-accounts-api-openapi.yml
- filename: fermyon-apps-api-openapi.yml
  format: yaml
  label: Fermyon Apps API
  slug: fermyon-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-apps-api-openapi.yml
- filename: fermyon-auth-tokens-api-openapi.yml
  format: yaml
  label: Fermyon Auth Tokens API
  slug: fermyon-auth-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-auth-tokens-api-openapi.yml
- filename: fermyon-channels-api-openapi.yml
  format: yaml
  label: Fermyon Channels API
  slug: fermyon-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-channels-api-openapi.yml
- filename: fermyon-custom-domains-api-openapi.yml
  format: yaml
  label: Fermyon Custom Domains API
  slug: fermyon-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-custom-domains-api-openapi.yml
- filename: fermyon-device-codes-api-openapi.yml
  format: yaml
  label: Fermyon Device Codes API
  slug: fermyon-device-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-device-codes-api-openapi.yml
- filename: fermyon-key-value-pairs-api-openapi.yml
  format: yaml
  label: Fermyon Key Value Pairs API
  slug: fermyon-key-value-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-key-value-pairs-api-openapi.yml
- filename: fermyon-key-value-stores-api-openapi.yml
  format: yaml
  label: Fermyon Key Value Stores API
  slug: fermyon-key-value-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-key-value-stores-api-openapi.yml
- filename: fermyon-oci-api-openapi.yml
  format: yaml
  label: Fermyon Oci API
  slug: fermyon-oci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-oci-api-openapi.yml
- filename: fermyon-payments-api-openapi.yml
  format: yaml
  label: Fermyon Payments API
  slug: fermyon-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-payments-api-openapi.yml
- filename: fermyon-personal-access-tokens-api-openapi.yml
  format: yaml
  label: Fermyon Personal Access Tokens API
  slug: fermyon-personal-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-personal-access-tokens-api-openapi.yml
- filename: fermyon-revisions-api-openapi.yml
  format: yaml
  label: Fermyon Revisions API
  slug: fermyon-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-revisions-api-openapi.yml
- filename: fermyon-sql-databases-api-openapi.yml
  format: yaml
  label: Fermyon Sql Databases API
  slug: fermyon-sql-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-sql-databases-api-openapi.yml
- filename: fermyon-variable-pairs-api-openapi.yml
  format: yaml
  label: Fermyon Variable Pairs API
  slug: fermyon-variable-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fermyon/openapi/fermyon-variable-pairs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fermyon.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 16:42:17 2027 GMT
  host: developer.fermyon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 17:30:56 2027 GMT
  host: www.fermyon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 16:43:21 2027 GMT
  host: cloud.fermyon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fermyon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fermyon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fermyon
provider_slug: fermyon
slug: fermyon-domain-security
source_filename: fermyon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.fermyon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:42:17 2027 GMT\n  hsts: null\n- host: www.fermyon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:30:56 2027 GMT\n  hsts: null\n- host: cloud.fermyon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:43:21 2027 GMT\n  hsts: false\ndomains:\n- domain: fermyon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fermyon/security/fermyon-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Compute
- Functions
- WebAssembly
- Serverless
- Edge Computing
- Serverless Functions
- Spin
- Developer Tools
---
