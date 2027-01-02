---
api_specs:
- filename: orchis-ai-me-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Me API
  slug: orchis-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-me-api-openapi.yml
- filename: orchis-ai-pulls-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Pulls API
  slug: orchis-ai-pulls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-pulls-api-openapi.yml
- filename: orchis-ai-repos-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Repos API
  slug: orchis-ai-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-repos-api-openapi.yml
- filename: orchis-ai-search-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Search API
  slug: orchis-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-search-api-openapi.yml
- filename: orchis-ai-stream-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Stream API
  slug: orchis-ai-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-stream-api-openapi.yml
- filename: orchis-ai-users-api-openapi.yml
  format: yaml
  label: Orchis.ai LLC Users API
  slug: orchis-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orchis-ai/openapi/orchis-ai-users-api-openapi.yml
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
  domain: orchis.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
hosts:
- cert_expires: Jan 25 05:47:29 2027 GMT
  host: orchis.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 05:22:15 2027 GMT
  host: foundry.orchis.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Orchis.ai LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orchis.ai LLC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Orchis.ai LLC
provider_slug: orchis-ai
slug: orchis-ai-domain-security
source_filename: orchis-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orchis.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:47:29 2027 GMT\n  hsts: false\n- host: foundry.orchis.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:22:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: orchis.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orchis-ai/security/orchis-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- Developer Tools
- Open Source
- Privacy
---
