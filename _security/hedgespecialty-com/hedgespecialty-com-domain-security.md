---
api_specs:
- filename: hedgespecialty-com-account-api-openapi.yml
  format: yaml
  label: Hedge Account API
  slug: hedgespecialty-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-account-api-openapi.yml
- filename: hedgespecialty-com-appetite-api-openapi.yml
  format: yaml
  label: Hedge Appetite API
  slug: hedgespecialty-com-appetite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-appetite-api-openapi.yml
- filename: hedgespecialty-com-auth-api-openapi.yml
  format: yaml
  label: Hedge Auth API
  slug: hedgespecialty-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-auth-api-openapi.yml
- filename: hedgespecialty-com-binding-api-openapi.yml
  format: yaml
  label: Hedge Binding API
  slug: hedgespecialty-com-binding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-binding-api-openapi.yml
- filename: hedgespecialty-com-carrier-quotes-api-openapi.yml
  format: yaml
  label: Hedge Carrier quotes API
  slug: hedgespecialty-com-carrier-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-carrier-quotes-api-openapi.yml
- filename: hedgespecialty-com-documents-api-openapi.yml
  format: yaml
  label: Hedge Documents API
  slug: hedgespecialty-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-documents-api-openapi.yml
- filename: hedgespecialty-com-market-access-api-openapi.yml
  format: yaml
  label: Hedge Market access API
  slug: hedgespecialty-com-market-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-market-access-api-openapi.yml
- filename: hedgespecialty-com-payments-api-openapi.yml
  format: yaml
  label: Hedge Payments API
  slug: hedgespecialty-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-payments-api-openapi.yml
- filename: hedgespecialty-com-policies-api-openapi.yml
  format: yaml
  label: Hedge Policies API
  slug: hedgespecialty-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-policies-api-openapi.yml
- filename: hedgespecialty-com-programs-api-openapi.yml
  format: yaml
  label: Hedge Programs API
  slug: hedgespecialty-com-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-programs-api-openapi.yml
- filename: hedgespecialty-com-requirements-api-openapi.yml
  format: yaml
  label: Hedge Requirements API
  slug: hedgespecialty-com-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-requirements-api-openapi.yml
- filename: hedgespecialty-com-submissions-api-openapi.yml
  format: yaml
  label: Hedge Submissions API
  slug: hedgespecialty-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-submissions-api-openapi.yml
- filename: hedgespecialty-com-webhooks-api-openapi.yml
  format: yaml
  label: Hedge Webhooks API
  slug: hedgespecialty-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgespecialty-com/openapi/hedgespecialty-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hedgespecialty.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 21:47:52 2027 GMT
  host: www.hedgespecialty.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 03:05:59 2027 GMT
  host: docs.hedgespecialty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 08:59:52 2027 GMT
  host: api.hedgespecialty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hedge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hedge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hedge
provider_slug: hedgespecialty-com
slug: hedgespecialty-com-domain-security
source_filename: hedgespecialty-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hedgespecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:47:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hedgespecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hedgespecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 08:59:52 2027 GMT\n  hsts: null\ndomains:\n- domain: hedgespecialty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/hedgespecialty-com/security/hedgespecialty-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Wholesale
- Brokerage
- Specialty
---
