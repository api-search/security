---
api_specs:
- filename: claroty-authenticate-api-openapi.yml
  format: yaml
  label: Claroty Authenticate API
  slug: claroty-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-authenticate-api-openapi.yml
- filename: claroty-health-api-openapi.yml
  format: yaml
  label: Claroty Health API
  slug: claroty-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-health-api-openapi.yml
- filename: claroty-is-key-registered-api-openapi.yml
  format: yaml
  label: Claroty Is Key Registered API
  slug: claroty-is-key-registered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-is-key-registered-api-openapi.yml
- filename: claroty-jwks-api-openapi.yml
  format: yaml
  label: Claroty Jwks API
  slug: claroty-jwks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-jwks-api-openapi.yml
- filename: claroty-jwthenticator-api-openapi.yml
  format: yaml
  label: Claroty JW Thenticator API
  slug: claroty-jwthenticator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-jwthenticator-api-openapi.yml
- filename: claroty-refresh-api-openapi.yml
  format: yaml
  label: Claroty Refresh API
  slug: claroty-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-refresh-api-openapi.yml
- filename: claroty-register-key-api-openapi.yml
  format: yaml
  label: Claroty Register Key API
  slug: claroty-register-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-register-key-api-openapi.yml
- filename: claroty-validate-api-openapi.yml
  format: yaml
  label: Claroty Validate API
  slug: claroty-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-validate-api-openapi.yml
- filename: claroty-validate-request-api-openapi.yml
  format: yaml
  label: Claroty Validate Request API
  slug: claroty-validate-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claroty/openapi/claroty-validate-request-api-openapi.yml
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
  domain: claroty.com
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
  - docusign
  - google
  - openai
hosts:
- cert_expires: Dec 31 16:52:02 2026 GMT
  host: www.claroty.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:51:58 2027 GMT
  host: community.claroty.com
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
name: Claroty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Claroty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Claroty
provider_slug: claroty
slug: claroty-domain-security
source_filename: claroty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.claroty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 16:52:02 2026 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: community.claroty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:51:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: claroty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claroty/security/claroty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- OT Security
- Cyber-Physical Systems
- IoT Security
- Industrial Control Systems
- Threat Detection
- Exposure Management
- Healthcare Security
---
