---
api_specs:
- filename: veracode-api-credentials-api-openapi.yml
  format: yaml
  label: Veracode API Credentials API
  slug: veracode-api-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-api-credentials-api-openapi.yml
- filename: veracode-applications-api-openapi.yml
  format: yaml
  label: Veracode Applications API
  slug: veracode-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-applications-api-openapi.yml
- filename: veracode-business-units-api-openapi.yml
  format: yaml
  label: Veracode Business Units API
  slug: veracode-business-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-business-units-api-openapi.yml
- filename: veracode-findings-api-openapi.yml
  format: yaml
  label: Veracode Findings API
  slug: veracode-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-findings-api-openapi.yml
- filename: veracode-manual-penetration-testing-api-openapi.yml
  format: yaml
  label: Veracode Manual Penetration Testing API
  slug: veracode-manual-penetration-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-manual-penetration-testing-api-openapi.yml
- filename: veracode-policy-evaluations-api-openapi.yml
  format: yaml
  label: Veracode Policy Evaluations API
  slug: veracode-policy-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-policy-evaluations-api-openapi.yml
- filename: veracode-reports-api-openapi.yml
  format: yaml
  label: Veracode Reports API
  slug: veracode-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-reports-api-openapi.yml
- filename: veracode-roles-api-openapi.yml
  format: yaml
  label: Veracode Roles API
  slug: veracode-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-roles-api-openapi.yml
- filename: veracode-sandboxes-api-openapi.yml
  format: yaml
  label: Veracode Sandboxes API
  slug: veracode-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-sandboxes-api-openapi.yml
- filename: veracode-teams-api-openapi.yml
  format: yaml
  label: Veracode Teams API
  slug: veracode-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-teams-api-openapi.yml
- filename: veracode-users-api-openapi.yml
  format: yaml
  label: Veracode Users API
  slug: veracode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veracode/openapi/veracode-users-api-openapi.yml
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
  domain: veracode.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - openai
  - slack
hosts:
- cert_expires: Feb 19 22:13:22 2027 GMT
  host: www.veracode.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 04:14:35 2027 GMT
  host: docs.veracode.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 04:14:35 2027 GMT
  host: api.veracode.com
  hsts: null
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
name: Veracode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veracode, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Veracode
provider_slug: veracode
slug: veracode-domain-security
source_filename: veracode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.veracode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:13:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.veracode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:14:35 2027 GMT\n  hsts: false\n- host: api.veracode.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:14:35 2027 GMT\n  hsts: null\ndomains:\n- domain: veracode.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - openai\n\
  \  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veracode/security/veracode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Application Security
- SAST
- DAST
- Software Composition Analysis
- Security Testing
- DevSecOps
---
