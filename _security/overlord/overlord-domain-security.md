---
api_specs:
- filename: overlord-actions-api-openapi.yml
  format: yaml
  label: Forfeit Actions API
  slug: overlord-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-actions-api-openapi.yml
- filename: overlord-ai-api-openapi.yml
  format: yaml
  label: Forfeit AI API
  slug: overlord-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-ai-api-openapi.yml
- filename: overlord-capabilities-api-openapi.yml
  format: yaml
  label: Forfeit Capabilities API
  slug: overlord-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-capabilities-api-openapi.yml
- filename: overlord-health-api-openapi.yml
  format: yaml
  label: Forfeit Health API
  slug: overlord-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-health-api-openapi.yml
- filename: overlord-well-known-api-openapi.yml
  format: yaml
  label: Forfeit .well Known API
  slug: overlord-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forfeit.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 20 14:32:04 2027 GMT
  host: www.forfeit.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 16:23:37 2027 GMT
  host: api.forfeit.app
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
- cert_expires: Feb 15 16:23:37 2027 GMT
  host: mcp.forfeit.app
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
name: Forfeit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forfeit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Forfeit
provider_slug: overlord
slug: overlord-domain-security
source_filename: overlord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forfeit.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 14:32:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.forfeit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:23:37 2027 GMT\n  hsts: null\n- host: mcp.forfeit.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:23:37 2027 GMT\n  hsts: null\ndomains:\n- domain: forfeit.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overlord/security/overlord-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Habits
- Productivity
- Accountability
- Artificial Intelligence
- MCP
- Consumer
- Y Combinator
---
