---
api_specs:
- filename: videogen-io-account-api-openapi.yml
  format: yaml
  label: VideoGen Account API
  slug: videogen-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-account-api-openapi.yml
- filename: videogen-io-assistant-api-openapi.yml
  format: yaml
  label: VideoGen Assistant API
  slug: videogen-io-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-assistant-api-openapi.yml
- filename: videogen-io-entities-api-openapi.yml
  format: yaml
  label: VideoGen Entities API
  slug: videogen-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-entities-api-openapi.yml
- filename: videogen-io-files-api-openapi.yml
  format: yaml
  label: VideoGen Files API
  slug: videogen-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-files-api-openapi.yml
- filename: videogen-io-projects-api-openapi.yml
  format: yaml
  label: VideoGen Projects API
  slug: videogen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-projects-api-openapi.yml
- filename: videogen-io-resources-api-openapi.yml
  format: yaml
  label: VideoGen Resources API
  slug: videogen-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-resources-api-openapi.yml
- filename: videogen-io-text-api-openapi.yml
  format: yaml
  label: VideoGen Text API
  slug: videogen-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-text-api-openapi.yml
- filename: videogen-io-tools-api-openapi.yml
  format: yaml
  label: VideoGen Tools API
  slug: videogen-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-tools-api-openapi.yml
- filename: videogen-io-webhook-events-api-openapi.yml
  format: yaml
  label: VideoGen Webhook events API
  slug: videogen-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-webhook-events-api-openapi.yml
- filename: videogen-io-webhooks-api-openapi.yml
  format: yaml
  label: VideoGen Webhooks API
  slug: videogen-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-webhooks-api-openapi.yml
- filename: videogen-io-workflows-api-openapi.yml
  format: yaml
  label: VideoGen Workflows API
  slug: videogen-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-workflows-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: videogen.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - google
  - stripe
hosts:
- cert_expires: Mar 10 05:44:30 2027 GMT
  host: videogen.io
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
- cert_expires: Feb  8 19:41:48 2027 GMT
  host: docs.videogen.io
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
- cert_expires: Feb 18 07:15:11 2027 GMT
  host: api.videogen.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VideoGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VideoGen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VideoGen
provider_slug: videogen-io
slug: videogen-io-domain-security
source_filename: videogen-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: videogen.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:44:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.videogen.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:41:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.videogen.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:15:11 2027 GMT\n  hsts: null\ndomains:\n- domain: videogen.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videogen-io/security/videogen-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Automation
- Platform
---
