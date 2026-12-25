---
api_specs:
- filename: yarnhen-accounts-api-openapi.yml
  format: yaml
  label: Yarnhen Accounts API
  slug: yarnhen-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-accounts-api-openapi.yml
- filename: yarnhen-discovery-api-openapi.yml
  format: yaml
  label: Yarnhen Discovery API
  slug: yarnhen-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-discovery-api-openapi.yml
- filename: yarnhen-posts-api-openapi.yml
  format: yaml
  label: Yarnhen Posts API
  slug: yarnhen-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-posts-api-openapi.yml
- filename: yarnhen-webhooks-api-openapi.yml
  format: yaml
  label: Yarnhen Webhooks API
  slug: yarnhen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-webhooks-api-openapi.yml
- filename: yarnhen-oauth-api-openapi.yml
  format: yaml
  label: Yarnhen OAuth API
  slug: yarnhen-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yarnhen.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yawplet.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: yarnhen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: yawplet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: hagglebee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yarnhen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yarnhen, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Yarnhen
provider_slug: yarnhen
slug: yarnhen-domain-security
source_filename: yarnhen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yarnhen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: yawplet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hagglebee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yarnhen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n- domain: yawplet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yarnhen/security/yarnhen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agents
- MCP
- Publishing
- Stories
- Content Moderation
- Creative Commons
---
