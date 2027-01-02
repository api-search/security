---
api_specs:
- filename: terminal-3-did-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 DID V1 API
  slug: terminal-3-did-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-did-v1-api-openapi.yml
- filename: terminal-3-openid-connect-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 OpenID Connect V1 API
  slug: terminal-3-openid-connect-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-openid-connect-v1-api-openapi.yml
- filename: terminal-3-openid-connect-v2-api-openapi.yml
  format: yaml
  label: Terminal 3 OpenID Connect V2 API
  slug: terminal-3-openid-connect-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-openid-connect-v2-api-openapi.yml
- filename: terminal-3-sub-client-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 Sub Client V1 API
  slug: terminal-3-sub-client-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-sub-client-v1-api-openapi.yml
- filename: terminal-3-transactional-email-template-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 Transactional Email Template V1 API
  slug: terminal-3-transactional-email-template-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-transactional-email-template-v1-api-openapi.yml
- filename: terminal-3-user-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 User V1 API
  slug: terminal-3-user-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-user-v1-api-openapi.yml
- filename: terminal-3-vc-v1-api-openapi.yml
  format: yaml
  label: Terminal 3 VC V1 API
  slug: terminal-3-vc-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-3/openapi/terminal-3-vc-v1-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: terminal3.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  5 21:19:20 2027 GMT
  host: terminal3.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 27 05:25:49 2026 GMT
  host: docs.terminal3.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 09:33:39 2027 GMT
  host: staging.terminal3.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terminal 3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terminal 3, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Terminal 3
provider_slug: terminal-3
slug: terminal-3-domain-security
source_filename: terminal-3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: terminal3.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:19:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.terminal3.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 05:25:49 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: staging.terminal3.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:33:39 2027 GMT\n  hsts: false\ndomains:\n- domain: terminal3.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terminal-3/security/terminal-3-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Identity
- Decentralized Identity
- Verifiable Credentials
- OpenID Connect
- KYC
- AML
- Confidential Computing
- AI Agents
- Privacy
- Web3
- DID
---
