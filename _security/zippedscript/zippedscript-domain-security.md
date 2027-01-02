---
api_specs:
- filename: zippedscript-authentication-api-openapi.yml
  format: yaml
  label: ZippedScript Authentication API
  slug: zippedscript-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-authentication-api-openapi.yml
- filename: zippedscript-direct-api-openapi.yml
  format: yaml
  label: ZippedScript Direct API
  slug: zippedscript-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-direct-api-openapi.yml
- filename: zippedscript-employment-api-openapi.yml
  format: yaml
  label: ZippedScript Employment API
  slug: zippedscript-employment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-employment-api-openapi.yml
- filename: zippedscript-institution-api-openapi.yml
  format: yaml
  label: ZippedScript Institution API
  slug: zippedscript-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-institution-api-openapi.yml
- filename: zippedscript-reference-checks-api-openapi.yml
  format: yaml
  label: ZippedScript Reference Checks API
  slug: zippedscript-reference-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-reference-checks-api-openapi.yml
- filename: zippedscript-user-api-openapi.yml
  format: yaml
  label: ZippedScript User API
  slug: zippedscript-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-user-api-openapi.yml
- filename: zippedscript-verification-api-openapi.yml
  format: yaml
  label: ZippedScript Verification API
  slug: zippedscript-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippedscript/openapi/zippedscript-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: zippedscript.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 21:21:59 2027 GMT
  host: www.zippedscript.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 09:45:49 2027 GMT
  host: docs.zippedscript.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 15:00:57 2027 GMT
  host: app.zippedscript.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZippedScript Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZippedScript, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ZippedScript
provider_slug: zippedscript
slug: zippedscript-domain-security
source_filename: zippedscript-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zippedscript.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:21:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: docs.zippedscript.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:45:49 2027 GMT\n  hsts: false\n- host: app.zippedscript.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:00:57 2027 GMT\n  hsts: null\ndomains:\n- domain: zippedscript.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zippedscript/security/zippedscript-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Education
- Verification
- Software-as-a-Service
- Background Checks
---
