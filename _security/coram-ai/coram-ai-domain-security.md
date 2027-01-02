---
api_specs:
- filename: coram-ai-alerts-api-openapi.yml
  format: yaml
  label: Coram Ai Alerts API
  slug: coram-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-alerts-api-openapi.yml
- filename: coram-ai-camera-groups-api-openapi.yml
  format: yaml
  label: Coram Ai Camera Groups API
  slug: coram-ai-camera-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-camera-groups-api-openapi.yml
- filename: coram-ai-cameras-api-openapi.yml
  format: yaml
  label: Coram Ai Cameras API
  slug: coram-ai-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-cameras-api-openapi.yml
- filename: coram-ai-doors-api-openapi.yml
  format: yaml
  label: Coram Ai Doors API
  slug: coram-ai-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-doors-api-openapi.yml
- filename: coram-ai-events-api-openapi.yml
  format: yaml
  label: Coram Ai Events API
  slug: coram-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-events-api-openapi.yml
- filename: coram-ai-locations-api-openapi.yml
  format: yaml
  label: Coram Ai Locations API
  slug: coram-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-locations-api-openapi.yml
- filename: coram-ai-nvrs-api-openapi.yml
  format: yaml
  label: Coram Ai Nvrs API
  slug: coram-ai-nvrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-nvrs-api-openapi.yml
- filename: coram-ai-reunification-api-openapi.yml
  format: yaml
  label: Coram Ai Reunification API
  slug: coram-ai-reunification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-reunification-api-openapi.yml
- filename: coram-ai-credentials-api-openapi.yml
  format: yaml
  label: Coram Ai Credentials API
  slug: coram-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-credentials-api-openapi.yml
- filename: coram-ai-permissions-api-openapi.yml
  format: yaml
  label: Coram Ai Permissions API
  slug: coram-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-permissions-api-openapi.yml
- filename: coram-ai-archives-api-openapi.yml
  format: yaml
  label: Coram Ai Archives API
  slug: coram-ai-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-archives-api-openapi.yml
- filename: coram-ai-downloads-api-openapi.yml
  format: yaml
  label: Coram Ai Downloads API
  slug: coram-ai-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-downloads-api-openapi.yml
- filename: coram-ai-face-profiles-api-openapi.yml
  format: yaml
  label: Coram Ai Face Profiles API
  slug: coram-ai-face-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-face-profiles-api-openapi.yml
- filename: coram-ai-webhooks-api-openapi.yml
  format: yaml
  label: Coram Ai Webhooks API
  slug: coram-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coram.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 07:10:04 2027 GMT
  host: coram.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: developer.coram.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.coram.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coram AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coram AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coram AI
provider_slug: coram-ai
slug: coram-ai-domain-security
source_filename: coram-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coram.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:10:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.coram.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\n- host: api.coram.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coram.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coram-ai/security/coram-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Physical Security
- Video Surveillance
- Access Control
- Artificial Intelligence
- Security Cameras
- Emergency Management
- Computer Vision
---
