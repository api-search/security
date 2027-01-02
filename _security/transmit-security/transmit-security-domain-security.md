---
api_specs:
- filename: transmit-security-applications-api-openapi.yml
  format: yaml
  label: Transmit Security Applications API
  slug: transmit-security-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-applications-api-openapi.yml
- filename: transmit-security-auth-api-openapi.yml
  format: yaml
  label: Transmit Security Auth API
  slug: transmit-security-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-auth-api-openapi.yml
- filename: transmit-security-manage-api-openapi.yml
  format: yaml
  label: Transmit Security Manage API
  slug: transmit-security-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-manage-api-openapi.yml
- filename: transmit-security-organizations-api-openapi.yml
  format: yaml
  label: Transmit Security Organizations API
  slug: transmit-security-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-organizations-api-openapi.yml
- filename: transmit-security-recommendation-api-openapi.yml
  format: yaml
  label: Transmit Security Recommendation API
  slug: transmit-security-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-recommendation-api-openapi.yml
- filename: transmit-security-token-api-openapi.yml
  format: yaml
  label: Transmit Security Token API
  slug: transmit-security-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-token-api-openapi.yml
- filename: transmit-security-users-api-openapi.yml
  format: yaml
  label: Transmit Security Users API
  slug: transmit-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-users-api-openapi.yml
- filename: transmit-security-verification-api-openapi.yml
  format: yaml
  label: Transmit Security Verification API
  slug: transmit-security-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transmit-security/openapi/transmit-security-verification-api-openapi.yml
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
  domain: transmitsecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - postman
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: transmitsecurity.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 17:30:30 2027 GMT
  host: transmitsecurity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 10:14:48 2027 GMT
  host: developer.transmitsecurity.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 14:09:40 2027 GMT
  host: api.transmitsecurity.io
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
name: Transmit Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transmit Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Transmit Security
provider_slug: transmit-security
slug: transmit-security-domain-security
source_filename: transmit-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transmitsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.transmitsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:14:48 2027 GMT\n  hsts: false\n- host: api.transmitsecurity.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 14:09:40 2027 GMT\n  hsts: null\ndomains:\n- domain: transmitsecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  - twilio\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: transmitsecurity.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transmit-security/security/transmit-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CIAM
- Identity
- Authentication
- Passkeys
- WebAuthn
- Fraud Prevention
- Risk Management
- Identity Verification
- Orchestration
- Security
- SSO
---
