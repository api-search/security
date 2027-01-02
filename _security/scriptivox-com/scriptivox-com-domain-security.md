---
api_specs:
- filename: scriptivox-com-account-api-openapi.yml
  format: yaml
  label: Scriptivox Account API
  slug: scriptivox-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-account-api-openapi.yml
- filename: scriptivox-com-discovery-api-openapi.yml
  format: yaml
  label: Scriptivox Discovery API
  slug: scriptivox-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-discovery-api-openapi.yml
- filename: scriptivox-com-feedback-api-openapi.yml
  format: yaml
  label: Scriptivox Feedback API
  slug: scriptivox-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-feedback-api-openapi.yml
- filename: scriptivox-com-status-api-openapi.yml
  format: yaml
  label: Scriptivox Status API
  slug: scriptivox-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-status-api-openapi.yml
- filename: scriptivox-com-transcriptions-api-openapi.yml
  format: yaml
  label: Scriptivox Transcriptions API
  slug: scriptivox-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-transcriptions-api-openapi.yml
- filename: scriptivox-com-uploads-api-openapi.yml
  format: yaml
  label: Scriptivox Uploads API
  slug: scriptivox-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-uploads-api-openapi.yml
- filename: scriptivox-com-webhooks-api-openapi.yml
  format: yaml
  label: Scriptivox Webhooks API
  slug: scriptivox-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-webhooks-api-openapi.yml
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
  domain: scriptivox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  5 22:35:49 2027 GMT
  host: scriptivox.com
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
- cert_expires: Feb 15 00:16:21 2027 GMT
  host: www.scriptivox.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:31:28 2027 GMT
  host: api.scriptivox.com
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
name: Scriptivox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scriptivox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scriptivox
provider_slug: scriptivox-com
slug: scriptivox-com-domain-security
source_filename: scriptivox-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scriptivox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 22:35:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.scriptivox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scriptivox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:31:28 2027 GMT\n  hsts: null\ndomains:\n- domain: scriptivox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scriptivox-com/security/scriptivox-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Transcription
- Audio
- Video
- Developer API
---
