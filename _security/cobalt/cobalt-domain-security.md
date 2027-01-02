---
api_specs:
- filename: cobalt-applications-api-openapi.yml
  format: yaml
  label: Cobalt Applications API
  slug: cobalt-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-applications-api-openapi.yml
- filename: cobalt-cobalt-hosted-api-openapi.yml
  format: yaml
  label: Cobalt Hosted API
  slug: cobalt-cobalt-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-cobalt-hosted-api-openapi.yml
- filename: cobalt-config-api-openapi.yml
  format: yaml
  label: Cobalt Config API
  slug: cobalt-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-config-api-openapi.yml
- filename: cobalt-datastores-api-openapi.yml
  format: yaml
  label: Cobalt Datastores API
  slug: cobalt-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-datastores-api-openapi.yml
- filename: cobalt-events-api-openapi.yml
  format: yaml
  label: Cobalt Events API
  slug: cobalt-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-events-api-openapi.yml
- filename: cobalt-executions-api-openapi.yml
  format: yaml
  label: Cobalt Executions API
  slug: cobalt-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-executions-api-openapi.yml
- filename: cobalt-linked-accounts-api-openapi.yml
  format: yaml
  label: Cobalt Linked Accounts API
  slug: cobalt-linked-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-linked-accounts-api-openapi.yml
- filename: cobalt-public-workflows-api-openapi.yml
  format: yaml
  label: Cobalt Public Workflows API
  slug: cobalt-public-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-public-workflows-api-openapi.yml
- filename: cobalt-session-token-api-openapi.yml
  format: yaml
  label: Cobalt Session Token API
  slug: cobalt-session-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-session-token-api-openapi.yml
- filename: cobalt-webhooks-api-openapi.yml
  format: yaml
  label: Cobalt Webhooks API
  slug: cobalt-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobalt/openapi/cobalt-webhooks-api-openapi.yml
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
  domain: gocobalt.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - hubspot
hosts:
- cert_expires: Jan 30 18:32:28 2027 GMT
  host: www.gocobalt.io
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
- cert_expires: Jun 22 12:51:14 2027 GMT
  host: docs.gocobalt.io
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
- cert_expires: Feb  2 02:12:54 2027 GMT
  host: api.gocobalt.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cobalt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cobalt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cobalt
provider_slug: cobalt
slug: cobalt-domain-security
source_filename: cobalt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gocobalt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:32:28 2027 GMT\n  hsts: false\n- host: docs.gocobalt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 12:51:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gocobalt.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:12:54 2027 GMT\n  hsts: null\ndomains:\n- domain: gocobalt.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cobalt/security/cobalt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Embedded iPaaS
- Integration
---
