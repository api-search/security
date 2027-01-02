---
api_specs:
- filename: streamyard-broadcasts-api-openapi.yml
  format: yaml
  label: StreamYard Broadcasts API
  slug: streamyard-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamyard/openapi/streamyard-broadcasts-api-openapi.yml
- filename: streamyard-destinations-api-openapi.yml
  format: yaml
  label: StreamYard Destinations API
  slug: streamyard-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamyard/openapi/streamyard-destinations-api-openapi.yml
- filename: streamyard-recordings-api-openapi.yml
  format: yaml
  label: StreamYard Recordings API
  slug: streamyard-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamyard/openapi/streamyard-recordings-api-openapi.yml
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
  domain: streamyard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 01:10:00 2027 GMT
  host: streamyard.com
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
- cert_expires: Mar  2 01:10:00 2027 GMT
  host: developers.streamyard.com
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
- cert_expires: Mar  2 01:10:00 2027 GMT
  host: api.streamyard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: StreamYard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StreamYard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: StreamYard
provider_slug: streamyard
slug: streamyard-domain-security
source_filename: streamyard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streamyard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:10:00 2027 GMT\n  hsts: false\n- host: developers.streamyard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:10:00 2027 GMT\n  hsts: false\n- host: api.streamyard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: streamyard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  -\
  \ docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streamyard/security/streamyard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Broadcasting
- Live Streaming
- Multistreaming
- Recording
- Video
---
