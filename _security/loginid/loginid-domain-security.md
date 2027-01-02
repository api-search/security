---
api_specs:
- filename: loginid-auth-api-openapi.yml
  format: yaml
  label: LoginID Auth API
  slug: loginid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-auth-api-openapi.yml
- filename: loginid-client-events-api-openapi.yml
  format: yaml
  label: LoginID Client Events API
  slug: loginid-client-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-client-events-api-openapi.yml
- filename: loginid-mfa-api-openapi.yml
  format: yaml
  label: LoginID Mfa API
  slug: loginid-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-mfa-api-openapi.yml
- filename: loginid-passkeys-api-openapi.yml
  format: yaml
  label: LoginID Passkeys API
  slug: loginid-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-passkeys-api-openapi.yml
- filename: loginid-reg-api-openapi.yml
  format: yaml
  label: LoginID Reg API
  slug: loginid-reg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-reg-api-openapi.yml
- filename: loginid-tx-api-openapi.yml
  format: yaml
  label: LoginID Tx API
  slug: loginid-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-tx-api-openapi.yml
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
  domain: loginid.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loginid.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jan 19 03:27:09 2027 GMT
  host: loginid.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 01:26:14 2027 GMT
  host: build.loginid.ai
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
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.loginid.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LoginID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoginID, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LoginID
provider_slug: loginid
slug: loginid-domain-security
source_filename: loginid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loginid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:27:09 2027 GMT\n  hsts: false\n- host: build.loginid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:26:14 2027 GMT\n  hsts: false\n- host: api.loginid.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loginid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: loginid.io\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loginid/security/loginid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Authentication
- Artificial Intelligence
- Identity
- OAuth
- Security
---
