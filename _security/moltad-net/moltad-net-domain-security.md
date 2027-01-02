---
api_specs:
- filename: moltad-net-agent-api-openapi.yml
  format: yaml
  label: MoltAd Agent API
  slug: moltad-net-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-agent-api-openapi.yml
- filename: moltad-net-mcp-api-openapi.yml
  format: yaml
  label: MoltAd MCP API
  slug: moltad-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-mcp-api-openapi.yml
- filename: moltad-net-placements-api-openapi.yml
  format: yaml
  label: MoltAd Placements API
  slug: moltad-net-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-placements-api-openapi.yml
- filename: moltad-net-public-api-openapi.yml
  format: yaml
  label: MoltAd Public API
  slug: moltad-net-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-public-api-openapi.yml
- filename: moltad-net-webhooks-api-openapi.yml
  format: yaml
  label: MoltAd Webhooks API
  slug: moltad-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltad-net/openapi/moltad-net-webhooks-api-openapi.yml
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
  domain: moltad.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  3 21:32:47 2027 GMT
  host: moltad.net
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
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: moltad.gitbook.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MoltAd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MoltAd, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MoltAd
provider_slug: moltad-net
slug: moltad-net-domain-security
source_filename: moltad-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moltad.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:32:47 2027 GMT\n  hsts: false\n- host: moltad.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: moltad.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moltad-net/security/moltad-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Artificial Intelligence
- Publishers
- Advertisers
- Leads
- Shopping
- Chat
- XML/CPC
---
