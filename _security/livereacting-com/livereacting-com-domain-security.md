---
api_specs:
- filename: livereacting-com-files-api-openapi.yml
  format: yaml
  label: LiveReacting Files API
  slug: livereacting-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-files-api-openapi.yml
- filename: livereacting-com-folders-api-openapi.yml
  format: yaml
  label: LiveReacting Folders API
  slug: livereacting-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-folders-api-openapi.yml
- filename: livereacting-com-layers-api-openapi.yml
  format: yaml
  label: LiveReacting Layers API
  slug: livereacting-com-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-layers-api-openapi.yml
- filename: livereacting-com-live-api-openapi.yml
  format: yaml
  label: LiveReacting Live API
  slug: livereacting-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-live-api-openapi.yml
- filename: livereacting-com-playback-api-openapi.yml
  format: yaml
  label: LiveReacting Playback API
  slug: livereacting-com-playback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-playback-api-openapi.yml
- filename: livereacting-com-projects-api-openapi.yml
  format: yaml
  label: LiveReacting Projects API
  slug: livereacting-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-projects-api-openapi.yml
- filename: livereacting-com-scenes-api-openapi.yml
  format: yaml
  label: LiveReacting Scenes API
  slug: livereacting-com-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-scenes-api-openapi.yml
- filename: livereacting-com-streaming-destinations-api-openapi.yml
  format: yaml
  label: LiveReacting Streaming Destinations API
  slug: livereacting-com-streaming-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-streaming-destinations-api-openapi.yml
- filename: livereacting-com-system-api-openapi.yml
  format: yaml
  label: LiveReacting System API
  slug: livereacting-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-system-api-openapi.yml
- filename: livereacting-com-workflows-api-openapi.yml
  format: yaml
  label: LiveReacting Workflows API
  slug: livereacting-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livereacting-com/openapi/livereacting-com-workflows-api-openapi.yml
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
  domain: livereacting.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 15 04:35:32 2027 GMT
  host: livereacting.com
  hsts: false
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
- cert_expires: Mar  2 06:33:41 2027 GMT
  host: developers.livereacting.com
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
- cert_expires: Feb  5 02:26:02 2027 GMT
  host: api.livereacting.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LiveReacting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LiveReacting, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LiveReacting
provider_slug: livereacting-com
slug: livereacting-com-domain-security
source_filename: livereacting-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: livereacting.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:35:32 2027 GMT\n  hsts: false\n- host: developers.livereacting.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:33:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.livereacting.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:26:02 2027 GMT\n  hsts: null\ndomains:\n- domain: livereacting.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/livereacting-com/security/livereacting-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Streaming
- Interactive
- Artificial Intelligence
- Video
- Software-as-a-Service
---
