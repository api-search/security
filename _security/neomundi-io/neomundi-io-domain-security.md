---
api_specs:
- filename: neomundi-io-discovery-api-openapi.yml
  format: yaml
  label: NeoMundi Discovery API
  slug: neomundi-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-discovery-api-openapi.yml
- filename: neomundi-io-evidence-api-openapi.yml
  format: yaml
  label: NeoMundi Evidence API
  slug: neomundi-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-evidence-api-openapi.yml
- filename: neomundi-io-exports-api-openapi.yml
  format: yaml
  label: NeoMundi Exports API
  slug: neomundi-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-exports-api-openapi.yml
- filename: neomundi-io-measurement-api-openapi.yml
  format: yaml
  label: NeoMundi Measurement API
  slug: neomundi-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-measurement-api-openapi.yml
- filename: neomundi-io-operations-api-openapi.yml
  format: yaml
  label: NeoMundi Operations API
  slug: neomundi-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neomundi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 18 18:21:42 2027 GMT
  host: neomundi.io
  hsts: true
  hsts_max_age: 16000000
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
- cert_expires: Mar 18 18:21:42 2027 GMT
  host: api.neomundi.io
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
name: NeoMundi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NeoMundi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NeoMundi
provider_slug: neomundi-io
slug: neomundi-io-domain-security
source_filename: neomundi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neomundi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 18:21:42 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: api.neomundi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 18:21:42 2027 GMT\n  hsts: null\ndomains:\n- domain: neomundi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neomundi-io/security/neomundi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Observability
- AI Governance
- LLM Evaluation
- Measurements
- Provenance
---
