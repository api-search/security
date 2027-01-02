---
api_specs:
- filename: vidmoat-com-account-api-openapi.yml
  format: yaml
  label: Vidmoat Account API
  slug: vidmoat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-account-api-openapi.yml
- filename: vidmoat-com-cast-api-openapi.yml
  format: yaml
  label: Vidmoat Cast API
  slug: vidmoat-com-cast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-cast-api-openapi.yml
- filename: vidmoat-com-generation-api-openapi.yml
  format: yaml
  label: Vidmoat Generation API
  slug: vidmoat-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-generation-api-openapi.yml
- filename: vidmoat-com-interactive-sites-api-openapi.yml
  format: yaml
  label: Vidmoat Interactive sites API
  slug: vidmoat-com-interactive-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-interactive-sites-api-openapi.yml
- filename: vidmoat-com-media-api-openapi.yml
  format: yaml
  label: Vidmoat Media API
  slug: vidmoat-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-media-api-openapi.yml
- filename: vidmoat-com-plugins-api-openapi.yml
  format: yaml
  label: Vidmoat Plugins API
  slug: vidmoat-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-plugins-api-openapi.yml
- filename: vidmoat-com-projects-api-openapi.yml
  format: yaml
  label: Vidmoat Projects API
  slug: vidmoat-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-projects-api-openapi.yml
- filename: vidmoat-com-rendering-api-openapi.yml
  format: yaml
  label: Vidmoat Rendering API
  slug: vidmoat-com-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-rendering-api-openapi.yml
- filename: vidmoat-com-social-agent-profiles-api-openapi.yml
  format: yaml
  label: Vidmoat Social agent profiles API
  slug: vidmoat-com-social-agent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-social-agent-profiles-api-openapi.yml
- filename: vidmoat-com-speech-engine-api-openapi.yml
  format: yaml
  label: Vidmoat Speech Engine API
  slug: vidmoat-com-speech-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-speech-engine-api-openapi.yml
- filename: vidmoat-com-telegram-bot-users-api-openapi.yml
  format: yaml
  label: Vidmoat Telegram bot users API
  slug: vidmoat-com-telegram-bot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-telegram-bot-users-api-openapi.yml
- filename: vidmoat-com-workspaces-api-openapi.yml
  format: yaml
  label: Vidmoat Workspaces API
  slug: vidmoat-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vidmoat.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 20:32:13 2027 GMT
  host: vidmoat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 16:32:28 2027 GMT
  host: developer.vidmoat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:20:24 2027 GMT
  host: api.vidmoat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vidmoat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vidmoat, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vidmoat
provider_slug: vidmoat-com
slug: vidmoat-com-domain-security
source_filename: vidmoat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vidmoat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:32:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.vidmoat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:32:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vidmoat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vidmoat.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vidmoat-com/security/vidmoat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Video Editing
- Software-as-a-Service
- Automation
- Media
---
