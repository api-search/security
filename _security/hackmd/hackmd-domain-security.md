---
api_specs:
- filename: hackmd-history-api-openapi.yml
  format: yaml
  label: HackMD History API
  slug: hackmd-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-history-api-openapi.yml
- filename: hackmd-profile-api-openapi.yml
  format: yaml
  label: HackMD Profile API
  slug: hackmd-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-profile-api-openapi.yml
- filename: hackmd-team-folders-api-openapi.yml
  format: yaml
  label: HackMD Team Folders API
  slug: hackmd-team-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-folders-api-openapi.yml
- filename: hackmd-team-notes-api-openapi.yml
  format: yaml
  label: HackMD Team Notes API
  slug: hackmd-team-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-notes-api-openapi.yml
- filename: hackmd-teams-api-openapi.yml
  format: yaml
  label: HackMD Teams API
  slug: hackmd-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-teams-api-openapi.yml
- filename: hackmd-trash-api-openapi.yml
  format: yaml
  label: HackMD Trash API
  slug: hackmd-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-trash-api-openapi.yml
- filename: hackmd-user-folders-api-openapi.yml
  format: yaml
  label: HackMD User Folders API
  slug: hackmd-user-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-user-folders-api-openapi.yml
- filename: hackmd-user-notes-api-openapi.yml
  format: yaml
  label: HackMD User Notes API
  slug: hackmd-user-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-user-notes-api-openapi.yml
- filename: hackmd-comments-api-openapi.yml
  format: yaml
  label: HackMD Comments API
  slug: hackmd-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-comments-api-openapi.yml
- filename: hackmd-team-webhooks-api-openapi.yml
  format: yaml
  label: HackMD Team Webhooks API
  slug: hackmd-team-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-team-webhooks-api-openapi.yml
- filename: hackmd-versions-api-openapi.yml
  format: yaml
  label: HackMD Versions API
  slug: hackmd-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-versions-api-openapi.yml
- filename: hackmd-webhooks-api-openapi.yml
  format: yaml
  label: HackMD Webhooks API
  slug: hackmd-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackmd/openapi/hackmd-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:support@hackmd.io"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hackmd.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jun 21 00:21:47 2027 GMT
  host: hackmd.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 21 00:21:47 2027 GMT
  host: api.hackmd.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HackMD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HackMD, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HackMD
provider_slug: hackmd
slug: hackmd-domain-security
source_filename: hackmd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hackmd.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 21 00:21:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hackmd.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 21 00:21:47 2027 GMT\n  hsts: null\ndomains:\n- domain: hackmd.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:support@hackmd.io\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hackmd/security/hackmd-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Markdown
- Collaboration
- Documentation
- Note Taking
- Knowledge Base
- Productivity
- Content
---
