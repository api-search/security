---
api_specs:
- filename: socotra-auth-api-openapi.yml
  format: yaml
  label: Socotra Auth API
  slug: socotra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-auth-api-openapi.yml
- filename: socotra-auxdata-api-openapi.yml
  format: yaml
  label: Socotra Auxdata API
  slug: socotra-auxdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-auxdata-api-openapi.yml
- filename: socotra-billing-api-openapi.yml
  format: yaml
  label: Socotra Billing API
  slug: socotra-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-billing-api-openapi.yml
- filename: socotra-business-stats-api-openapi.yml
  format: yaml
  label: Socotra Business Stats API
  slug: socotra-business-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-business-stats-api-openapi.yml
- filename: socotra-claim-api-openapi.yml
  format: yaml
  label: Socotra Claim API
  slug: socotra-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-claim-api-openapi.yml
- filename: socotra-compliance-api-openapi.yml
  format: yaml
  label: Socotra Compliance API
  slug: socotra-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-compliance-api-openapi.yml
- filename: socotra-config-api-openapi.yml
  format: yaml
  label: Socotra Config API
  slug: socotra-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-config-api-openapi.yml
- filename: socotra-contact-api-openapi.yml
  format: yaml
  label: Socotra Contact API
  slug: socotra-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-contact-api-openapi.yml
- filename: socotra-document-api-openapi.yml
  format: yaml
  label: Socotra Document API
  slug: socotra-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-document-api-openapi.yml
- filename: socotra-event-api-openapi.yml
  format: yaml
  label: Socotra Event API
  slug: socotra-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-event-api-openapi.yml
- filename: socotra-migration-api-openapi.yml
  format: yaml
  label: Socotra Migration API
  slug: socotra-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-migration-api-openapi.yml
- filename: socotra-payment-execution-api-openapi.yml
  format: yaml
  label: Socotra Payment Execution API
  slug: socotra-payment-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-payment-execution-api-openapi.yml
- filename: socotra-plugin-api-openapi.yml
  format: yaml
  label: Socotra Plugin API
  slug: socotra-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-plugin-api-openapi.yml
- filename: socotra-policy-api-openapi.yml
  format: yaml
  label: Socotra Policy API
  slug: socotra-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-policy-api-openapi.yml
- filename: socotra-producers-api-openapi.yml
  format: yaml
  label: Socotra Producers API
  slug: socotra-producers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-producers-api-openapi.yml
- filename: socotra-resource-api-openapi.yml
  format: yaml
  label: Socotra Resource API
  slug: socotra-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-resource-api-openapi.yml
- filename: socotra-search-api-openapi.yml
  format: yaml
  label: Socotra Search API
  slug: socotra-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-search-api-openapi.yml
- filename: socotra-work-management-api-openapi.yml
  format: yaml
  label: Socotra Work Management API
  slug: socotra-work-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socotra/openapi/socotra-work-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: socotra.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: May  1 13:35:45 2027 GMT
  host: socotra.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 13:35:45 2027 GMT
  host: docs.socotra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:40:37 2027 GMT
  host: api.sandbox.socotra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Socotra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Socotra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Socotra
provider_slug: socotra
slug: socotra-domain-security
source_filename: socotra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 13:35:45 2027 GMT\n  hsts: false\n- host: docs.socotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 13:35:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sandbox.socotra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:40:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socotra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socotra/security/socotra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurtech
- Insurance
- Core Platform
- Policy Administration
- Billing
- Claims
- Underwriting
- MCP
- Invoicing
---
