---
api_specs:
- filename: makeaivideo-ai-auth-api-openapi.yml
  format: yaml
  label: MakeAIVideo Auth API
  slug: makeaivideo-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-auth-api-openapi.yml
- filename: makeaivideo-ai-brand-kit-api-openapi.yml
  format: yaml
  label: MakeAIVideo Brand kit API
  slug: makeaivideo-ai-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-brand-kit-api-openapi.yml
- filename: makeaivideo-ai-characters-api-openapi.yml
  format: yaml
  label: MakeAIVideo Characters API
  slug: makeaivideo-ai-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-characters-api-openapi.yml
- filename: makeaivideo-ai-ideas-api-openapi.yml
  format: yaml
  label: MakeAIVideo Ideas API
  slug: makeaivideo-ai-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-ideas-api-openapi.yml
- filename: makeaivideo-ai-introspection-api-openapi.yml
  format: yaml
  label: MakeAIVideo Introspection API
  slug: makeaivideo-ai-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-introspection-api-openapi.yml
- filename: makeaivideo-ai-music-api-openapi.yml
  format: yaml
  label: MakeAIVideo Music API
  slug: makeaivideo-ai-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-music-api-openapi.yml
- filename: makeaivideo-ai-publishing-api-openapi.yml
  format: yaml
  label: MakeAIVideo Publishing API
  slug: makeaivideo-ai-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-publishing-api-openapi.yml
- filename: makeaivideo-ai-scripts-api-openapi.yml
  format: yaml
  label: MakeAIVideo Scripts API
  slug: makeaivideo-ai-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-scripts-api-openapi.yml
- filename: makeaivideo-ai-uploads-api-openapi.yml
  format: yaml
  label: MakeAIVideo Uploads API
  slug: makeaivideo-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-uploads-api-openapi.yml
- filename: makeaivideo-ai-videos-api-openapi.yml
  format: yaml
  label: MakeAIVideo Videos API
  slug: makeaivideo-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-videos-api-openapi.yml
- filename: makeaivideo-ai-voices-api-openapi.yml
  format: yaml
  label: MakeAIVideo Voices API
  slug: makeaivideo-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-voices-api-openapi.yml
- filename: makeaivideo-ai-webhooks-api-openapi.yml
  format: yaml
  label: MakeAIVideo Webhooks API
  slug: makeaivideo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-webhooks-api-openapi.yml
- filename: makeaivideo-ai-workspace-api-openapi.yml
  format: yaml
  label: MakeAIVideo Workspace API
  slug: makeaivideo-ai-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeaivideo-ai/openapi/makeaivideo-ai-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: makeaivideo.ai
    published: true
  dnssec: true
  dnssec_validated: false
  domain: makeaivideo.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 17:54:36 2027 GMT
  host: makeaivideo.ai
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
- cert_expires: Jan 27 07:26:36 2027 GMT
  host: app.makeaivideo.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MakeAIVideo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MakeAIVideo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MakeAIVideo
provider_slug: makeaivideo-ai
slug: makeaivideo-ai-domain-security
source_filename: makeaivideo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makeaivideo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:54:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.makeaivideo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:26:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: makeaivideo.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: makeaivideo.ai\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/makeaivideo-ai/security/makeaivideo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Video Generation
- Social Media Content
- Advertising
- Developer API
---
