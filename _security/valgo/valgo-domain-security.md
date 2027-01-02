---
api_specs:
- filename: valgo-compute-api-openapi.yml
  format: yaml
  label: Valgo Compute API
  slug: valgo-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-compute-api-openapi.yml
- filename: valgo-compute-batch-api-openapi.yml
  format: yaml
  label: Valgo Compute Batch API
  slug: valgo-compute-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-compute-batch-api-openapi.yml
- filename: valgo-compute-depot-route-api-openapi.yml
  format: yaml
  label: Valgo Compute Depot Route API
  slug: valgo-compute-depot-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-compute-depot-route-api-openapi.yml
- filename: valgo-compute-route-api-openapi.yml
  format: yaml
  label: Valgo Compute Route API
  slug: valgo-compute-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-compute-route-api-openapi.yml
- filename: valgo-health-api-openapi.yml
  format: yaml
  label: Valgo Health API
  slug: valgo-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-health-api-openapi.yml
- filename: valgo-manifest-api-openapi.yml
  format: yaml
  label: Valgo Manifest API
  slug: valgo-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-manifest-api-openapi.yml
- filename: valgo-request-api-key-api-openapi.yml
  format: yaml
  label: Valgo Request Api Key API
  slug: valgo-request-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-request-api-key-api-openapi.yml
- filename: valgo-filters-api-openapi.yml
  format: yaml
  label: Valgo Filters API
  slug: valgo-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-filters-api-openapi.yml
- filename: valgo-regions-api-openapi.yml
  format: yaml
  label: Valgo Regions API
  slug: valgo-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valgo/openapi/valgo-regions-api-openapi.yml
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
  domain: valgo.ai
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
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: humanbaselines.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 07:40:39 2027 GMT
  host: valgo.ai
  hsts: false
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
- cert_expires: Mar 10 14:29:00 2027 GMT
  host: docs.humanbaselines.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 16:35:55 2027 GMT
  host: humanbaselines.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Valgo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valgo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Valgo
provider_slug: valgo
slug: valgo-domain-security
source_filename: valgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valgo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:40:39 2027 GMT\n  hsts: false\n- host: docs.humanbaselines.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:29:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: humanbaselines.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:35:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: valgo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: humanbaselines.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valgo/security/valgo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Insurance
- Risk Management
- Autonomous Vehicles
- Robotics
- Artificial Intelligence
- Safety Validation
- Actuarial
---
