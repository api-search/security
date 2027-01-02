---
api_specs:
- filename: agentsandboxes-fyi-academy-api-openapi.yml
  format: yaml
  label: AgentSandboxes Academy API
  slug: agentsandboxes-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-academy-api-openapi.yml
- filename: agentsandboxes-fyi-admin-api-openapi.yml
  format: yaml
  label: AgentSandboxes Admin API
  slug: agentsandboxes-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-admin-api-openapi.yml
- filename: agentsandboxes-fyi-categories-api-openapi.yml
  format: yaml
  label: AgentSandboxes Categories API
  slug: agentsandboxes-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-categories-api-openapi.yml
- filename: agentsandboxes-fyi-certificates-api-openapi.yml
  format: yaml
  label: AgentSandboxes Certificates API
  slug: agentsandboxes-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-certificates-api-openapi.yml
- filename: agentsandboxes-fyi-listings-api-openapi.yml
  format: yaml
  label: AgentSandboxes Listings API
  slug: agentsandboxes-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-listings-api-openapi.yml
- filename: agentsandboxes-fyi-places-api-openapi.yml
  format: yaml
  label: AgentSandboxes Places API
  slug: agentsandboxes-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-places-api-openapi.yml
- filename: agentsandboxes-fyi-product-categories-api-openapi.yml
  format: yaml
  label: AgentSandboxes Product Categories API
  slug: agentsandboxes-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-product-categories-api-openapi.yml
- filename: agentsandboxes-fyi-products-api-openapi.yml
  format: yaml
  label: AgentSandboxes Products API
  slug: agentsandboxes-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-products-api-openapi.yml
- filename: agentsandboxes-fyi-sources-api-openapi.yml
  format: yaml
  label: AgentSandboxes Sources API
  slug: agentsandboxes-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-sources-api-openapi.yml
- filename: agentsandboxes-fyi-sponsor-api-openapi.yml
  format: yaml
  label: AgentSandboxes Sponsor API
  slug: agentsandboxes-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-sponsor-api-openapi.yml
- filename: agentsandboxes-fyi-stats-api-openapi.yml
  format: yaml
  label: AgentSandboxes Stats API
  slug: agentsandboxes-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsandboxes-fyi/openapi/agentsandboxes-fyi-stats-api-openapi.yml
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
  domain: agentsandboxes.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:54:18 2027 GMT
  host: agentsandboxes.fyi
  hsts: true
  hsts_max_age: 63072000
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
name: AgentSandboxes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentSandboxes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AgentSandboxes
provider_slug: agentsandboxes-fyi
slug: agentsandboxes-fyi-domain-security
source_filename: agentsandboxes-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsandboxes.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:54:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentsandboxes.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsandboxes-fyi/security/agentsandboxes-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Sandbox
- Cloud
- Directory
---
