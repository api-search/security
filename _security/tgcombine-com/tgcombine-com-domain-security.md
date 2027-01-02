---
api_specs:
- filename: tgcombine-com-accounts-api-openapi.yml
  format: yaml
  label: TGCombine Accounts API
  slug: tgcombine-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-accounts-api-openapi.yml
- filename: tgcombine-com-agent-api-openapi.yml
  format: yaml
  label: TGCombine Agent API
  slug: tgcombine-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-agent-api-openapi.yml
- filename: tgcombine-com-billing-api-openapi.yml
  format: yaml
  label: TGCombine Billing API
  slug: tgcombine-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-billing-api-openapi.yml
- filename: tgcombine-com-comment-blacklist-api-openapi.yml
  format: yaml
  label: TGCombine Comment Blacklist API
  slug: tgcombine-com-comment-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-comment-blacklist-api-openapi.yml
- filename: tgcombine-com-library-api-openapi.yml
  format: yaml
  label: TGCombine Library API
  slug: tgcombine-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-library-api-openapi.yml
- filename: tgcombine-com-market-api-openapi.yml
  format: yaml
  label: TGCombine Market API
  slug: tgcombine-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-market-api-openapi.yml
- filename: tgcombine-com-notifications-api-openapi.yml
  format: yaml
  label: TGCombine Notifications API
  slug: tgcombine-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-notifications-api-openapi.yml
- filename: tgcombine-com-proxies-api-openapi.yml
  format: yaml
  label: TGCombine Proxies API
  slug: tgcombine-com-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-proxies-api-openapi.yml
- filename: tgcombine-com-stats-api-openapi.yml
  format: yaml
  label: TGCombine Stats API
  slug: tgcombine-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-stats-api-openapi.yml
- filename: tgcombine-com-tasks-api-openapi.yml
  format: yaml
  label: TGCombine Tasks API
  slug: tgcombine-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tgcombine.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 22:46:47 2027 GMT
  host: tgcombine.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TGCombine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TGCombine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TGCombine
provider_slug: tgcombine-com
slug: tgcombine-com-domain-security
source_filename: tgcombine-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tgcombine.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:46:47 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: tgcombine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tgcombine-com/security/tgcombine-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telegram
- Automation
- Cloud
- Messaging
---
