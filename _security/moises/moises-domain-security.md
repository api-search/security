---
api_specs:
- filename: moises-application-api-openapi.yml
  format: yaml
  label: Moises Application API
  slug: moises-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moises/openapi/moises-application-api-openapi.yml
- filename: moises-jobs-api-openapi.yml
  format: yaml
  label: Moises Jobs API
  slug: moises-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moises/openapi/moises-jobs-api-openapi.yml
- filename: moises-upload-api-openapi.yml
  format: yaml
  label: Moises Upload API
  slug: moises-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moises/openapi/moises-upload-api-openapi.yml
- filename: moises-workflows-api-openapi.yml
  format: yaml
  label: Moises Workflows API
  slug: moises-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moises/openapi/moises-workflows-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moises.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: music.ai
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
hosts:
- cert_expires: Feb 27 04:00:49 2027 GMT
  host: moises.ai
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
- cert_expires: Mar  2 06:13:12 2027 GMT
  host: music.ai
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
- cert_expires: Mar  2 06:13:12 2027 GMT
  host: api.music.ai
  hsts: null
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
name: Moises Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moises, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Moises
provider_slug: moises
slug: moises-domain-security
source_filename: moises-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moises.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: music.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.music.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:13:12 2027 GMT\n  hsts: null\ndomains:\n- domain: moises.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  -\
  \ apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: music.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moises/security/moises-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Audio
- Artificial Intelligence
- Machine Learning
- Stem Separation
- Audio Processing
- Media
- Developer Platform
- SDK
---
