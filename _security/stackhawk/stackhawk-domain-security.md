---
api_specs:
- filename: stackhawk-api-authentication-api-openapi.yml
  format: yaml
  label: StackHawk Api Authentication API
  slug: stackhawk-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-api-authentication-api-openapi.yml
- filename: stackhawk-applications-api-openapi.yml
  format: yaml
  label: StackHawk Applications API
  slug: stackhawk-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-applications-api-openapi.yml
- filename: stackhawk-global-configuration-api-openapi.yml
  format: yaml
  label: StackHawk Global Configuration API
  slug: stackhawk-global-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-global-configuration-api-openapi.yml
- filename: stackhawk-hosted-oas-api-openapi.yml
  format: yaml
  label: StackHawk Hosted OAS API
  slug: stackhawk-hosted-oas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-hosted-oas-api-openapi.yml
- filename: stackhawk-organization-teams-api-openapi.yml
  format: yaml
  label: StackHawk Organization Teams API
  slug: stackhawk-organization-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-organization-teams-api-openapi.yml
- filename: stackhawk-organizations-api-openapi.yml
  format: yaml
  label: StackHawk Organizations API
  slug: stackhawk-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-organizations-api-openapi.yml
- filename: stackhawk-perch-api-openapi.yml
  format: yaml
  label: StackHawk Perch API
  slug: stackhawk-perch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-perch-api-openapi.yml
- filename: stackhawk-profile-scans-api-openapi.yml
  format: yaml
  label: StackHawk Profile Scans API
  slug: stackhawk-profile-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-profile-scans-api-openapi.yml
- filename: stackhawk-reports-api-openapi.yml
  format: yaml
  label: StackHawk Reports API
  slug: stackhawk-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-reports-api-openapi.yml
- filename: stackhawk-repositories-api-openapi.yml
  format: yaml
  label: StackHawk Repositories API
  slug: stackhawk-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-repositories-api-openapi.yml
- filename: stackhawk-scan-configuration-api-openapi.yml
  format: yaml
  label: StackHawk Scan Configuration API
  slug: stackhawk-scan-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-scan-configuration-api-openapi.yml
- filename: stackhawk-scan-policies-api-openapi.yml
  format: yaml
  label: StackHawk Scan Policies API
  slug: stackhawk-scan-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-scan-policies-api-openapi.yml
- filename: stackhawk-scan-results-api-openapi.yml
  format: yaml
  label: StackHawk Scan Results API
  slug: stackhawk-scan-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-scan-results-api-openapi.yml
- filename: stackhawk-user-api-openapi.yml
  format: yaml
  label: StackHawk User API
  slug: stackhawk-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackhawk/openapi/stackhawk-user-api-openapi.yml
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
  domain: stackhawk.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 30 05:41:52 2027 GMT
  host: www.stackhawk.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 02:47:29 2027 GMT
  host: apidocs.stackhawk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 10 23:59:59 2027 GMT
  host: api.stackhawk.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: StackHawk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StackHawk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StackHawk
provider_slug: stackhawk
slug: stackhawk-domain-security
source_filename: stackhawk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stackhawk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:41:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apidocs.stackhawk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:47:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stackhawk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stackhawk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n\
  \  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackhawk/security/stackhawk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Security
- Application Security
- DAST
- Security Testing
- Vulnerability Management
---
