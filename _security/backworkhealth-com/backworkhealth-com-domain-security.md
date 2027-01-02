---
api_specs:
- filename: backworkhealth-com-agent-tools-api-openapi.yml
  format: yaml
  label: Backwork Agent Tools API
  slug: backworkhealth-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-agent-tools-api-openapi.yml
- filename: backworkhealth-com-certified-releases-api-openapi.yml
  format: yaml
  label: Backwork Certified Releases API
  slug: backworkhealth-com-certified-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-certified-releases-api-openapi.yml
- filename: backworkhealth-com-claims-api-openapi.yml
  format: yaml
  label: Backwork Claims API
  slug: backworkhealth-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-claims-api-openapi.yml
- filename: backworkhealth-com-codes-api-openapi.yml
  format: yaml
  label: Backwork Codes API
  slug: backworkhealth-com-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-codes-api-openapi.yml
- filename: backworkhealth-com-compliance-api-openapi.yml
  format: yaml
  label: Backwork Compliance API
  slug: backworkhealth-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-compliance-api-openapi.yml
- filename: backworkhealth-com-coverage-api-openapi.yml
  format: yaml
  label: Backwork Coverage API
  slug: backworkhealth-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-coverage-api-openapi.yml
- filename: backworkhealth-com-drugs-api-openapi.yml
  format: yaml
  label: Backwork Drugs API
  slug: backworkhealth-com-drugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-drugs-api-openapi.yml
- filename: backworkhealth-com-health-api-openapi.yml
  format: yaml
  label: Backwork Health API
  slug: backworkhealth-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-health-api-openapi.yml
- filename: backworkhealth-com-policies-api-openapi.yml
  format: yaml
  label: Backwork Policies API
  slug: backworkhealth-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-policies-api-openapi.yml
- filename: backworkhealth-com-prior-auth-api-openapi.yml
  format: yaml
  label: Backwork Prior Auth API
  slug: backworkhealth-com-prior-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-prior-auth-api-openapi.yml
- filename: backworkhealth-com-reference-api-openapi.yml
  format: yaml
  label: Backwork Reference API
  slug: backworkhealth-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-reference-api-openapi.yml
- filename: backworkhealth-com-spending-api-openapi.yml
  format: yaml
  label: Backwork Spending API
  slug: backworkhealth-com-spending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-spending-api-openapi.yml
- filename: backworkhealth-com-webhooks-api-openapi.yml
  format: yaml
  label: Backwork Webhooks API
  slug: backworkhealth-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backworkhealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 10:59:50 2027 GMT
  host: backworkhealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 19:51:05 2027 GMT
  host: developers.backworkhealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Backwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backwork, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Backwork
provider_slug: backworkhealth-com
slug: backworkhealth-com-domain-security
source_filename: backworkhealth-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: backworkhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:59:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.backworkhealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: backworkhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backworkhealth-com/security/backworkhealth-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Healthcare
- Insurance
- Policy
- Medicare
- Compliance
---
