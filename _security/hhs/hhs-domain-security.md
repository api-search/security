---
api_specs:
- filename: hhs-agency-v1-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Agency v1 API
  slug: hhs-agency-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-agency-v1-api-openapi.yml
- filename: hhs-application-alpha-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Application Alpha API
  slug: hhs-application-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-application-alpha-api-openapi.yml
- filename: hhs-award-recommendation-alpha-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Award Recommendation Alpha API
  slug: hhs-award-recommendation-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-award-recommendation-alpha-api-openapi.yml
- filename: hhs-commongrants-protocol-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) CommonGrants Protocol API
  slug: hhs-commongrants-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-commongrants-protocol-api-openapi.yml
- filename: hhs-competition-alpha-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Competition Alpha API
  slug: hhs-competition-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-competition-alpha-api-openapi.yml
- filename: hhs-extract-v1-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Extract v1 API
  slug: hhs-extract-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-extract-v1-api-openapi.yml
- filename: hhs-file-v1-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) File v1 API
  slug: hhs-file-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-file-v1-api-openapi.yml
- filename: hhs-form-alpha-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Form Alpha API
  slug: hhs-form-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-form-alpha-api-openapi.yml
- filename: hhs-health-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Health API
  slug: hhs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-health-api-openapi.yml
- filename: hhs-internal-v1-admin-only-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Internal v1 - Admin Only API
  slug: hhs-internal-v1-admin-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-internal-v1-admin-only-api-openapi.yml
- filename: hhs-local-only-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) LOCAL ONLY API
  slug: hhs-local-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-local-only-api-openapi.yml
- filename: hhs-opportunity-v1-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Opportunity v1 API
  slug: hhs-opportunity-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-opportunity-v1-api-openapi.yml
- filename: hhs-opportunity-v1-for-grantors-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Opportunity v1 - for Grantors API
  slug: hhs-opportunity-v1-for-grantors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-opportunity-v1-for-grantors-api-openapi.yml
- filename: hhs-organization-v1-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Organization v1 API
  slug: hhs-organization-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-organization-v1-api-openapi.yml
- filename: hhs-user-v1-internal-only-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) User v1 - Internal Only API
  slug: hhs-user-v1-internal-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-user-v1-internal-only-api-openapi.yml
- filename: hhs-workflow-api-openapi.yml
  format: yaml
  label: HHS (US Department of Health and Human Services) Workflow API
  slug: hhs-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hhs/openapi/hhs-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fda.gov
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - cisco
  - microsoft
  - openai
  - webex
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: health.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  4 21:21:06 2027 GMT
  host: open.fda.gov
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
- cert_expires: Jan 18 11:21:29 2027 GMT
  host: api.fda.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 00:13:07 2027 GMT
  host: odphp.health.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HHS (US Department of Health and Human Services) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HHS (US Department of Health and Human Services), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HHS (US Department of Health and Human Services)
provider_slug: hhs
slug: hhs-domain-security
source_filename: hhs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: open.fda.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 21:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fda.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 11:21:29 2027 GMT\n  hsts: null\n- host: odphp.health.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 00:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fda.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - cisco\n  - microsoft\n  - openai\n  - webex\n  mx: 4\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: health.gov\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hhs/security/hhs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Health
- Public Health
- Grants
- Interoperability
- FHIR
- Government
- Open Data
- FDA
- HRSA
- ONC
---
