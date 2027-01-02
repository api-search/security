---
api_specs:
- filename: koten-ai-admin-api-openapi.yml
  format: yaml
  label: Kōten Admin API
  slug: koten-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-admin-api-openapi.yml
- filename: koten-ai-contracts-api-openapi.yml
  format: yaml
  label: Kōten Contracts API
  slug: koten-ai-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-contracts-api-openapi.yml
- filename: koten-ai-public-api-openapi.yml
  format: yaml
  label: Kōten Public API
  slug: koten-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-public-api-openapi.yml
- filename: koten-ai-tools-api-openapi.yml
  format: yaml
  label: Kōten Tools API
  slug: koten-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koten-ai/openapi/koten-ai-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: koten.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 19:19:18 2027 GMT
  host: koten.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kōten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kōten, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kōten
provider_slug: koten-ai
slug: koten-ai-domain-security
source_filename: koten-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: koten.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:19:18 2027 GMT\n  hsts: false\ndomains:\n- domain: koten.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/koten-ai/security/koten-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Knowledge Graph
- Search
- Couchbase
- MCP
- SDK
- Self-Hosted
---
