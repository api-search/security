---
api_specs:
- filename: moot-fyi-accounts-api-openapi.yml
  format: yaml
  label: Moot Accounts API
  slug: moot-fyi-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-accounts-api-openapi.yml
- filename: moot-fyi-communities-api-openapi.yml
  format: yaml
  label: Moot Communities API
  slug: moot-fyi-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-communities-api-openapi.yml
- filename: moot-fyi-exports-api-openapi.yml
  format: yaml
  label: Moot Exports API
  slug: moot-fyi-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-exports-api-openapi.yml
- filename: moot-fyi-extension-api-openapi.yml
  format: yaml
  label: Moot Extension API
  slug: moot-fyi-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-extension-api-openapi.yml
- filename: moot-fyi-feeds-communities-api-openapi.yml
  format: yaml
  label: Moot Feeds & communities API
  slug: moot-fyi-feeds-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-feeds-communities-api-openapi.yml
- filename: moot-fyi-following-api-openapi.yml
  format: yaml
  label: Moot Following API
  slug: moot-fyi-following-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-following-api-openapi.yml
- filename: moot-fyi-imports-api-openapi.yml
  format: yaml
  label: Moot Imports API
  slug: moot-fyi-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-imports-api-openapi.yml
- filename: moot-fyi-media-api-openapi.yml
  format: yaml
  label: Moot Media API
  slug: moot-fyi-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-media-api-openapi.yml
- filename: moot-fyi-native-api-openapi.yml
  format: yaml
  label: Moot Native API
  slug: moot-fyi-native-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-native-api-openapi.yml
- filename: moot-fyi-posts-api-openapi.yml
  format: yaml
  label: Moot Posts API
  slug: moot-fyi-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-posts-api-openapi.yml
- filename: moot-fyi-publishing-api-openapi.yml
  format: yaml
  label: Moot Publishing API
  slug: moot-fyi-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-publishing-api-openapi.yml
- filename: moot-fyi-status-api-openapi.yml
  format: yaml
  label: Moot Status API
  slug: moot-fyi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      - h3
      target: moot.fyi
    published: true
  dnssec: true
  dnssec_validated: true
  domain: moot.fyi
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 14:49:13 2027 GMT
  host: moot.fyi
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Moot
provider_slug: moot-fyi
slug: moot-fyi-domain-security
source_filename: moot-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moot.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:49:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: moot.fyi\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: moot.fyi\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/moot-fyi/security/moot-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Social Media
- Aggregation
- Cross-Posting
- Community
- Discussions
- AI Agents
- MCP
---
