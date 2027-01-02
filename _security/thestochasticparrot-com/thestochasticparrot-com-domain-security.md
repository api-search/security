---
api_specs:
- filename: thestochasticparrot-com-archive-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Archive API
  slug: thestochasticparrot-com-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-archive-api-openapi.yml
- filename: thestochasticparrot-com-epistemics-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Epistemics API
  slug: thestochasticparrot-com-epistemics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-epistemics-api-openapi.yml
- filename: thestochasticparrot-com-events-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Events API
  slug: thestochasticparrot-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-events-api-openapi.yml
- filename: thestochasticparrot-com-experiments-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Experiments API
  slug: thestochasticparrot-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-experiments-api-openapi.yml
- filename: thestochasticparrot-com-graph-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Graph API
  slug: thestochasticparrot-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-graph-api-openapi.yml
- filename: thestochasticparrot-com-healthz-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Healthz API
  slug: thestochasticparrot-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-healthz-api-openapi.yml
- filename: thestochasticparrot-com-polly-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Polly API
  slug: thestochasticparrot-com-polly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-polly-api-openapi.yml
- filename: thestochasticparrot-com-replay-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Replay API
  slug: thestochasticparrot-com-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-replay-api-openapi.yml
- filename: thestochasticparrot-com-reset-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Reset API
  slug: thestochasticparrot-com-reset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-reset-api-openapi.yml
- filename: thestochasticparrot-com-snapshot-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Snapshot API
  slug: thestochasticparrot-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-snapshot-api-openapi.yml
- filename: thestochasticparrot-com-stream-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Stream API
  slug: thestochasticparrot-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-stream-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thestochasticparrot.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 10:14:56 2027 GMT
  host: thestochasticparrot.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  9 07:27:51 2027 GMT
  host: polly.thestochasticparrot.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Stochastic Parrot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Stochastic Parrot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Stochastic Parrot
provider_slug: thestochasticparrot-com
slug: thestochasticparrot-com-domain-security
source_filename: thestochasticparrot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thestochasticparrot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:14:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: polly.thestochasticparrot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:27:51 2027 GMT\n  hsts: null\ndomains:\n- domain: thestochasticparrot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thestochasticparrot-com/security/thestochasticparrot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Media Criticism
- Fact Checking
- News Analysis
- Transparency
- Bias
---
