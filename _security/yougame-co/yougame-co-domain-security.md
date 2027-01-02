---
api_specs:
- filename: yougame-co-agent-api-openapi.yml
  format: yaml
  label: YouGame Agent API
  slug: yougame-co-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-agent-api-openapi.yml
- filename: yougame-co-check-build-api-openapi.yml
  format: yaml
  label: YouGame Check Build API
  slug: yougame-co-check-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-check-build-api-openapi.yml
- filename: yougame-co-publish-md-api-openapi.yml
  format: yaml
  label: YouGame Publish.md API
  slug: yougame-co-publish-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-publish-md-api-openapi.yml
- filename: yougame-co-sdk-md-api-openapi.yml
  format: yaml
  label: YouGame Sdk.md API
  slug: yougame-co-sdk-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-sdk-md-api-openapi.yml
- filename: yougame-co-upload-api-openapi.yml
  format: yaml
  label: YouGame Upload API
  slug: yougame-co-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yougame.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 03:21:17 2027 GMT
  host: yougame.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YouGame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YouGame, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: YouGame
provider_slug: yougame-co
slug: yougame-co-domain-security
source_filename: yougame-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yougame.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 03:21:17 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: yougame.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yougame-co/security/yougame-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Browser Games
- Community
- User Generated Content
---
