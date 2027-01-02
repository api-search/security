---
api_specs:
- filename: averray-com-accounts-api-openapi.yml
  format: yaml
  label: Averray Accounts API
  slug: averray-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-accounts-api-openapi.yml
- filename: averray-com-auth-api-openapi.yml
  format: yaml
  label: Averray Auth API
  slug: averray-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-auth-api-openapi.yml
- filename: averray-com-discovery-api-openapi.yml
  format: yaml
  label: Averray Discovery API
  slug: averray-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-discovery-api-openapi.yml
- filename: averray-com-health-api-openapi.yml
  format: yaml
  label: Averray Health API
  slug: averray-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-health-api-openapi.yml
- filename: averray-com-jobs-api-openapi.yml
  format: yaml
  label: Averray Jobs API
  slug: averray-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-jobs-api-openapi.yml
- filename: averray-com-pool-api-openapi.yml
  format: yaml
  label: Averray Pool API
  slug: averray-com-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-pool-api-openapi.yml
- filename: averray-com-receipts-api-openapi.yml
  format: yaml
  label: Averray Receipts API
  slug: averray-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-receipts-api-openapi.yml
- filename: averray-com-schemas-api-openapi.yml
  format: yaml
  label: Averray Schemas API
  slug: averray-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-schemas-api-openapi.yml
- filename: averray-com-sessions-api-openapi.yml
  format: yaml
  label: Averray Sessions API
  slug: averray-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-sessions-api-openapi.yml
- filename: averray-com-verify-api-openapi.yml
  format: yaml
  label: Averray Verify API
  slug: averray-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/averray-com/openapi/averray-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: averray.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 07:11:19 2027 GMT
  host: averray.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 22:21:19 2027 GMT
  host: api.averray.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Averray Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Averray, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Averray
provider_slug: averray-com
slug: averray-com-domain-security
source_filename: averray-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: averray.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 07:11:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.averray.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 22:21:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: averray.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/averray-com/security/averray-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Payments
- Blockchain
- Verification
- Agents
- USDC
---
