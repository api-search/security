---
api_specs:
- filename: latch-access-management-api-openapi.yml
  format: yaml
  label: Latch Access Management API
  slug: latch-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-access-management-api-openapi.yml
- filename: latch-buildings-api-openapi.yml
  format: yaml
  label: Latch Buildings API
  slug: latch-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-buildings-api-openapi.yml
- filename: latch-doors-and-keys-api-openapi.yml
  format: yaml
  label: Latch Doors and Keys API
  slug: latch-doors-and-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-doors-and-keys-api-openapi.yml
- filename: latch-partner-authentication-api-openapi.yml
  format: yaml
  label: Latch Partner Authentication API
  slug: latch-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-partner-authentication-api-openapi.yml
- filename: latch-user-authentication-api-openapi.yml
  format: yaml
  label: Latch User Authentication API
  slug: latch-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-user-authentication-api-openapi.yml
- filename: latch-users-api-openapi.yml
  format: yaml
  label: Latch Users API
  slug: latch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: door.com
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
  - facebook
  - google
  - microsoft
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: latchaccess.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - google
hosts:
- cert_expires: Feb 16 19:30:56 2027 GMT
  host: door.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 20:33:07 2027 GMT
  host: developers.door.com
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
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: rest.latchaccess.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Latch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Latch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Latch
provider_slug: latch
slug: latch-domain-security
source_filename: latch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: door.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.door.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:33:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rest.latchaccess.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: door.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: latchaccess.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/latch/security/latch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Smart-Access
- IoT
- Property Management
- Security
---
