---
api_specs:
- filename: workday-security-account-signons-api-openapi.yml
  format: yaml
  label: Workday Security Account Signons API
  slug: workday-security-account-signons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-account-signons-api-openapi.yml
- filename: workday-security-audit-logs-api-openapi.yml
  format: yaml
  label: Workday Security Audit Logs API
  slug: workday-security-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-audit-logs-api-openapi.yml
- filename: workday-security-authentication-configuration-api-openapi.yml
  format: yaml
  label: Workday Security Authentication Configuration API
  slug: workday-security-authentication-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-authentication-configuration-api-openapi.yml
- filename: workday-security-compliance-reports-api-openapi.yml
  format: yaml
  label: Workday Security Compliance Reports API
  slug: workday-security-compliance-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-compliance-reports-api-openapi.yml
- filename: workday-security-domain-security-policies-api-openapi.yml
  format: yaml
  label: Workday Security Domain Security Policies API
  slug: workday-security-domain-security-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-domain-security-policies-api-openapi.yml
- filename: workday-security-oauth-tokens-api-openapi.yml
  format: yaml
  label: Workday Security OAuth Tokens API
  slug: workday-security-oauth-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-oauth-tokens-api-openapi.yml
- filename: workday-security-security-audit-api-openapi.yml
  format: yaml
  label: Workday Security Audit API
  slug: workday-security-security-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-security-audit-api-openapi.yml
- filename: workday-security-security-group-members-api-openapi.yml
  format: yaml
  label: Workday Security Group Members API
  slug: workday-security-security-group-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-security-group-members-api-openapi.yml
- filename: workday-security-security-groups-api-openapi.yml
  format: yaml
  label: Workday Security Groups API
  slug: workday-security-security-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-security-groups-api-openapi.yml
- filename: workday-security-sessions-api-openapi.yml
  format: yaml
  label: Workday Security Sessions API
  slug: workday-security-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-sessions-api-openapi.yml
- filename: workday-security-unidentified-signons-api-openapi.yml
  format: yaml
  label: Workday Security Unidentified Signons API
  slug: workday-security-unidentified-signons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-unidentified-signons-api-openapi.yml
- filename: workday-security-user-accounts-api-openapi.yml
  format: yaml
  label: Workday Security User Accounts API
  slug: workday-security-user-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-security/openapi/workday-security-user-accounts-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workday.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Jun 29 00:09:34 2027 GMT
  host: community.workday.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.workday.com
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
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: doc.workday.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workday Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workday Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workday Security
provider_slug: workday-security
slug: workday-security-domain-security
source_filename: workday-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: community.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: www.workday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: workday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n\
  \  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workday-security/security/workday-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Control
- Audit
- Authentication
- Compliance
- Enterprise
- Identity and Access Management
- Privacy
- SAML
- Security
- SSO
- Identity Federation
---
