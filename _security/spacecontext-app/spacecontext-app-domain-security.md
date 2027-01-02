---
api_specs:
- filename: spacecontext-app-agent-api-openapi.yml
  format: yaml
  label: Space Context Agent API
  slug: spacecontext-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-agent-api-openapi.yml
- filename: spacecontext-app-auth-api-openapi.yml
  format: yaml
  label: Space Context Auth API
  slug: spacecontext-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-auth-api-openapi.yml
- filename: spacecontext-app-capture-profiles-api-openapi.yml
  format: yaml
  label: Space Context Capture Profiles API
  slug: spacecontext-app-capture-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-capture-profiles-api-openapi.yml
- filename: spacecontext-app-frames-api-openapi.yml
  format: yaml
  label: Space Context Frames API
  slug: spacecontext-app-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-frames-api-openapi.yml
- filename: spacecontext-app-me-api-openapi.yml
  format: yaml
  label: Space Context Me API
  slug: spacecontext-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-me-api-openapi.yml
- filename: spacecontext-app-media-api-openapi.yml
  format: yaml
  label: Space Context Media API
  slug: spacecontext-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-media-api-openapi.yml
- filename: spacecontext-app-openapi-json-api-openapi.yml
  format: yaml
  label: Space Context Openapi.json API
  slug: spacecontext-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-openapi-json-api-openapi.yml
- filename: spacecontext-app-scans-api-openapi.yml
  format: yaml
  label: Space Context Scans API
  slug: spacecontext-app-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-scans-api-openapi.yml
- filename: spacecontext-app-search-api-openapi.yml
  format: yaml
  label: Space Context Search API
  slug: spacecontext-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-search-api-openapi.yml
- filename: spacecontext-app-space-context-api-api-openapi.yml
  format: yaml
  label: Space Context Space Context API
  slug: spacecontext-app-space-context-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-space-context-api-api-openapi.yml
- filename: spacecontext-app-spaces-api-openapi.yml
  format: yaml
  label: Space Context Spaces API
  slug: spacecontext-app-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-spaces-api-openapi.yml
- filename: spacecontext-app-wallet-api-openapi.yml
  format: yaml
  label: Space Context Wallet API
  slug: spacecontext-app-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spacecontext.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 11:32:43 2027 GMT
  host: spacecontext.app
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  7 20:10:27 2027 GMT
  host: api.spacecontext.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Space Context Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Space Context, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Space Context
provider_slug: spacecontext-app
slug: spacecontext-app-domain-security
source_filename: spacecontext-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spacecontext.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:32:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spacecontext.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:10:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spacecontext.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spacecontext-app/security/spacecontext-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Home Inventory
- Real Estate
- Insurance
- AI Agents
- Facilities
---
