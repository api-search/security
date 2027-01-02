---
api_specs:
- filename: theirstack-com-api-keys-api-openapi.yml
  format: yaml
  label: TheirStack API Keys API
  slug: theirstack-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-api-keys-api-openapi.yml
- filename: theirstack-com-app-urls-api-openapi.yml
  format: yaml
  label: TheirStack App URLs API
  slug: theirstack-com-app-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-app-urls-api-openapi.yml
- filename: theirstack-com-billing-api-openapi.yml
  format: yaml
  label: TheirStack Billing API
  slug: theirstack-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-billing-api-openapi.yml
- filename: theirstack-com-catalog-api-openapi.yml
  format: yaml
  label: TheirStack Catalog API
  slug: theirstack-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-catalog-api-openapi.yml
- filename: theirstack-com-companies-api-openapi.yml
  format: yaml
  label: TheirStack Companies API
  slug: theirstack-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-companies-api-openapi.yml
- filename: theirstack-com-company-lists-api-openapi.yml
  format: yaml
  label: TheirStack Company Lists API
  slug: theirstack-com-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-company-lists-api-openapi.yml
- filename: theirstack-com-credit-consumption-api-openapi.yml
  format: yaml
  label: TheirStack Credit Consumption API
  slug: theirstack-com-credit-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-credit-consumption-api-openapi.yml
- filename: theirstack-com-datasets-api-openapi.yml
  format: yaml
  label: TheirStack Datasets API
  slug: theirstack-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-datasets-api-openapi.yml
- filename: theirstack-com-email-preferences-api-openapi.yml
  format: yaml
  label: TheirStack Email Preferences API
  slug: theirstack-com-email-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-email-preferences-api-openapi.yml
- filename: theirstack-com-jobs-api-openapi.yml
  format: yaml
  label: TheirStack Jobs API
  slug: theirstack-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-jobs-api-openapi.yml
- filename: theirstack-com-requests-api-openapi.yml
  format: yaml
  label: TheirStack Requests API
  slug: theirstack-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-requests-api-openapi.yml
- filename: theirstack-com-saved-searches-api-openapi.yml
  format: yaml
  label: TheirStack Saved Searches API
  slug: theirstack-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-saved-searches-api-openapi.yml
- filename: theirstack-com-webhooks-api-openapi.yml
  format: yaml
  label: TheirStack Webhooks API
  slug: theirstack-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theirstack-com/openapi/theirstack-com-webhooks-api-openapi.yml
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
  domain: theirstack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 18 01:54:51 2027 GMT
  host: theirstack.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 09:46:20 2027 GMT
  host: api.theirstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TheirStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheirStack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TheirStack
provider_slug: theirstack-com
slug: theirstack-com-domain-security
source_filename: theirstack-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theirstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:54:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.theirstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:46:20 2027 GMT\n  hsts: null\ndomains:\n- domain: theirstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theirstack-com/security/theirstack-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Technology
- Data
- Hiring
- Software-as-a-Service
---
