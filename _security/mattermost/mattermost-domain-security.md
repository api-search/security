---
api_specs:
- filename: mattermost-asyncapi.yml
  format: yaml
  label: Mattermost WebSocket API
  slug: websocket-api
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/mattermost/refs/heads/main/asyncapi/mattermost-asyncapi.yml
- filename: mattermost-channels-api-openapi.yml
  format: yaml
  label: Mattermost Channels API
  slug: mattermost-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermost/openapi/mattermost-channels-api-openapi.yml
- filename: mattermost-posts-api-openapi.yml
  format: yaml
  label: Mattermost Posts API
  slug: mattermost-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermost/openapi/mattermost-posts-api-openapi.yml
- filename: mattermost-teams-api-openapi.yml
  format: yaml
  label: Mattermost Teams API
  slug: mattermost-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermost/openapi/mattermost-teams-api-openapi.yml
- filename: mattermost-users-api-openapi.yml
  format: yaml
  label: Mattermost Users API
  slug: mattermost-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattermost/openapi/mattermost-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mattermost.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
  - zoom
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-mattermost-server.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 15:01:39 2027 GMT
  host: mattermost.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 13 05:33:09 2027 GMT
  host: api.mattermost.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: your-mattermost-server.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mattermost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mattermost, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mattermost
provider_slug: mattermost
slug: mattermost-domain-security
source_filename: mattermost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mattermost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:01:39 2027 GMT\n  hsts: false\n- host: api.mattermost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 05:33:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-mattermost-server.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mattermost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-mattermost-server.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mattermost/security/mattermost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Collaboration
- Team Chat
- Open Source
- DevOps
- Self-Hosted
- Real-Time
---
