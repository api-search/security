---
api_specs:
- filename: screenpipe-activity-api-openapi.yml
  format: yaml
  label: Screenpipe Activity API
  slug: screenpipe-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-activity-api-openapi.yml
- filename: screenpipe-audio-api-openapi.yml
  format: yaml
  label: Screenpipe Audio API
  slug: screenpipe-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-audio-api-openapi.yml
- filename: screenpipe-cloud-archive-api-openapi.yml
  format: yaml
  label: Screenpipe Cloud Archive API
  slug: screenpipe-cloud-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-cloud-archive-api-openapi.yml
- filename: screenpipe-cloud-sync-api-openapi.yml
  format: yaml
  label: Screenpipe Cloud Sync API
  slug: screenpipe-cloud-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-cloud-sync-api-openapi.yml
- filename: screenpipe-data-management-api-openapi.yml
  format: yaml
  label: Screenpipe Data Management API
  slug: screenpipe-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-data-management-api-openapi.yml
- filename: screenpipe-data-retention-api-openapi.yml
  format: yaml
  label: Screenpipe Data Retention API
  slug: screenpipe-data-retention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-data-retention-api-openapi.yml
- filename: screenpipe-database-api-openapi.yml
  format: yaml
  label: Screenpipe Database API
  slug: screenpipe-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-database-api-openapi.yml
- filename: screenpipe-elements-api-openapi.yml
  format: yaml
  label: Screenpipe Elements API
  slug: screenpipe-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-elements-api-openapi.yml
- filename: screenpipe-experimental-api-openapi.yml
  format: yaml
  label: Screenpipe Experimental API
  slug: screenpipe-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-experimental-api-openapi.yml
- filename: screenpipe-frames-api-openapi.yml
  format: yaml
  label: Screenpipe Frames API
  slug: screenpipe-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-frames-api-openapi.yml
- filename: screenpipe-meetings-api-openapi.yml
  format: yaml
  label: Screenpipe Meetings API
  slug: screenpipe-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-meetings-api-openapi.yml
- filename: screenpipe-memories-api-openapi.yml
  format: yaml
  label: Screenpipe Memories API
  slug: screenpipe-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-memories-api-openapi.yml
- filename: screenpipe-search-api-openapi.yml
  format: yaml
  label: Screenpipe Search API
  slug: screenpipe-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-search-api-openapi.yml
- filename: screenpipe-speakers-api-openapi.yml
  format: yaml
  label: Screenpipe Speakers API
  slug: screenpipe-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-speakers-api-openapi.yml
- filename: screenpipe-system-api-openapi.yml
  format: yaml
  label: Screenpipe System API
  slug: screenpipe-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-system-api-openapi.yml
- filename: screenpipe-tags-api-openapi.yml
  format: yaml
  label: Screenpipe Tags API
  slug: screenpipe-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-tags-api-openapi.yml
- filename: screenpipe-vault-api-openapi.yml
  format: yaml
  label: Screenpipe Vault API
  slug: screenpipe-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-vault-api-openapi.yml
- filename: screenpipe-vision-api-openapi.yml
  format: yaml
  label: Screenpipe Vision API
  slug: screenpipe-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenpipe/openapi/screenpipe-vision-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: screenpi.pe
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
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
  domain: screenpipe.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 03:28:53 2027 GMT
  host: screenpi.pe
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 18:06:55 2027 GMT
  host: docs.screenpipe.com
  hsts: true
  hsts_max_age: 63072000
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
name: Screenpipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Screenpipe, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Screenpipe
provider_slug: screenpipe
slug: screenpipe-domain-security
source_filename: screenpipe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenpi.pe\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:28:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.screenpipe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:06:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: screenpi.pe\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: screenpipe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenpipe/security/screenpipe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Screen Recording
- Screen Memory
- Audio Transcription
- Meeting Intelligence
- Local-First
- Privacy
- AI Agents
- MCP
- Developer Tools
- Productivity
---
