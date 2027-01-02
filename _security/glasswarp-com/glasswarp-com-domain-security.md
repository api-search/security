---
api_specs:
- filename: glasswarp-com-agent-api-openapi.yml
  format: yaml
  label: glasswarp-com Agent API
  slug: glasswarp-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-agent-api-openapi.yml
- filename: glasswarp-com-api-keys-api-openapi.yml
  format: yaml
  label: glasswarp-com API Keys API
  slug: glasswarp-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-api-keys-api-openapi.yml
- filename: glasswarp-com-apps-api-openapi.yml
  format: yaml
  label: glasswarp-com Apps API
  slug: glasswarp-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-apps-api-openapi.yml
- filename: glasswarp-com-grounding-api-openapi.yml
  format: yaml
  label: glasswarp-com Grounding API
  slug: glasswarp-com-grounding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-grounding-api-openapi.yml
- filename: glasswarp-com-input-api-openapi.yml
  format: yaml
  label: glasswarp-com Input API
  slug: glasswarp-com-input-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-input-api-openapi.yml
- filename: glasswarp-com-rigs-api-openapi.yml
  format: yaml
  label: glasswarp-com Rigs API
  slug: glasswarp-com-rigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-rigs-api-openapi.yml
- filename: glasswarp-com-screenshots-api-openapi.yml
  format: yaml
  label: glasswarp-com Screenshots API
  slug: glasswarp-com-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-screenshots-api-openapi.yml
- filename: glasswarp-com-sessions-api-openapi.yml
  format: yaml
  label: glasswarp-com Sessions API
  slug: glasswarp-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-sessions-api-openapi.yml
- filename: glasswarp-com-streaming-api-openapi.yml
  format: yaml
  label: glasswarp-com Streaming API
  slug: glasswarp-com-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-streaming-api-openapi.yml
- filename: glasswarp-com-webhooks-api-openapi.yml
  format: yaml
  label: glasswarp-com Webhooks API
  slug: glasswarp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasswarp-com/openapi/glasswarp-com-webhooks-api-openapi.yml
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
  domain: glasswarp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 00:22:58 2027 GMT
  host: glasswarp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 19:27:47 2027 GMT
  host: docs.glasswarp.com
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
- cert_expires: Feb 17 11:31:42 2027 GMT
  host: signal.glasswarp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: glasswarp-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for glasswarp-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: glasswarp-com
provider_slug: glasswarp-com
slug: glasswarp-com-domain-security
source_filename: glasswarp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glasswarp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:22:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.glasswarp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:27:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: signal.glasswarp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:31:42 2027 GMT\n  hsts: null\ndomains:\n- domain: glasswarp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glasswarp-com/security/glasswarp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- Windows
- RPA
---
