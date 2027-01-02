---
api_specs:
- filename: agent-manager-dev-docs-api-openapi.yml
  format: yaml
  label: agent-manager-dev Docs API
  slug: agent-manager-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-manager-dev/openapi/agent-manager-dev-docs-api-openapi.yml
- filename: agent-manager-dev-meta-api-openapi.yml
  format: yaml
  label: agent-manager-dev Meta API
  slug: agent-manager-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-manager-dev/openapi/agent-manager-dev-meta-api-openapi.yml
- filename: agent-manager-dev-product-api-openapi.yml
  format: yaml
  label: agent-manager-dev Product API
  slug: agent-manager-dev-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-manager-dev/openapi/agent-manager-dev-product-api-openapi.yml
- filename: agent-manager-dev-releases-api-openapi.yml
  format: yaml
  label: agent-manager-dev Releases API
  slug: agent-manager-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-manager-dev/openapi/agent-manager-dev-releases-api-openapi.yml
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
  domain: agent-manager.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 00:21:14 2027 GMT
  host: agent-manager.dev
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
name: agent-manager-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agent-manager-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: agent-manager-dev
provider_slug: agent-manager-dev
slug: agent-manager-dev-domain-security
source_filename: agent-manager-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agent-manager.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:21:14 2027 GMT\n  hsts: false\ndomains:\n- domain: agent-manager.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent-manager-dev/security/agent-manager-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Terminal
- Open Source
- Go
---
