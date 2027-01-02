---
api_specs:
- filename: appomni-policies-api-openapi.yml
  format: yaml
  label: AppOmni Policies API
  slug: appomni-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-policies-api-openapi.yml
- filename: appomni-monitored-services-api-openapi.yml
  format: yaml
  label: AppOmni Monitored Services API
  slug: appomni-monitored-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-monitored-services-api-openapi.yml
- filename: appomni-identity-api-openapi.yml
  format: yaml
  label: AppOmni Identity and Access API
  slug: appomni-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-identity-api-openapi.yml
- filename: appomni-agentguard-api-openapi.yml
  format: yaml
  label: AppOmni Agent Guard API
  slug: appomni-agentguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-agentguard-api-openapi.yml
- filename: appomni-ao-developer-platform-api-openapi.yml
  format: yaml
  label: AppOmni AO Developer Platform API
  slug: appomni-ao-developer-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-ao-developer-platform-api-openapi.yml
- filename: appomni-audit-logs-api-openapi.yml
  format: yaml
  label: AppOmni Audit Logs API
  slug: appomni-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-audit-logs-api-openapi.yml
- filename: appomni-authorization-tokens-api-openapi.yml
  format: yaml
  label: AppOmni Authorization Tokens API
  slug: appomni-authorization-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-authorization-tokens-api-openapi.yml
- filename: appomni-beta-policy-assessment-stats-api-openapi.yml
  format: yaml
  label: AppOmni [Beta] Policy Assessment Stats API
  slug: appomni-beta-policy-assessment-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-beta-policy-assessment-stats-api-openapi.yml
- filename: appomni-custom-field-values-for-a-monitored-service-api-openapi.yml
  format: yaml
  label: AppOmni Custom Field Values for a Monitored Service API
  slug: appomni-custom-field-values-for-a-monitored-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-custom-field-values-for-a-monitored-service-api-openapi.yml
- filename: appomni-custom-fields-api-openapi.yml
  format: yaml
  label: AppOmni Custom Fields API
  slug: appomni-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-custom-fields-api-openapi.yml
- filename: appomni-discovery-api-openapi.yml
  format: yaml
  label: AppOmni Discovery API
  slug: appomni-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-discovery-api-openapi.yml
- filename: appomni-insights-api-openapi.yml
  format: yaml
  label: AppOmni Insights API
  slug: appomni-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-insights-api-openapi.yml
- filename: appomni-marlin-ai-api-openapi.yml
  format: yaml
  label: AppOmni Marlin AI API
  slug: appomni-marlin-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-marlin-ai-api-openapi.yml
- filename: appomni-posture-findings-api-openapi.yml
  format: yaml
  label: AppOmni Posture Findings API
  slug: appomni-posture-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-posture-findings-api-openapi.yml
- filename: appomni-reports-api-openapi.yml
  format: yaml
  label: AppOmni Reports API
  slug: appomni-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-reports-api-openapi.yml
- filename: appomni-scim-user-management-api-openapi.yml
  format: yaml
  label: AppOmni SCIM User Management API
  slug: appomni-scim-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-scim-user-management-api-openapi.yml
- filename: appomni-users-and-roles-api-openapi.yml
  format: yaml
  label: AppOmni Users and Roles API
  slug: appomni-users-and-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-users-and-roles-api-openapi.yml
- filename: appomni-valuelist-api-openapi.yml
  format: yaml
  label: AppOmni Value List API
  slug: appomni-valuelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appomni/openapi/appomni-valuelist-api-openapi.yml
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
  domain: appomni.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - cisco
  - docusign
  - google
  - hubspot
  - miro
  - openai
  - postman
hosts:
- cert_expires: Mar 12 19:54:35 2027 GMT
  host: appomni.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 09:54:41 2027 GMT
  host: api.appomni.com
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
name: AppOmni Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppOmni, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AppOmni
provider_slug: appomni
slug: appomni-domain-security
source_filename: appomni-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appomni.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:54:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: api.appomni.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 09:54:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: appomni.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - cisco\n  - docusign\n  - google\n  - hubspot\n  - miro\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appomni/security/appomni-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SaaS Security
- SSPM
- Compliance
- Threat Detection
- CASB
- Zero Trust
- Identity
- SCIM
- AI Security
- Posture Management
---
