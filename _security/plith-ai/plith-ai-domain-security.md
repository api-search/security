---
api_specs:
- filename: plith-ai-auth-api-openapi.yml
  format: yaml
  label: Plith Auth API
  slug: plith-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-auth-api-openapi.yml
- filename: plith-ai-billing-api-openapi.yml
  format: yaml
  label: Plith Billing API
  slug: plith-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-billing-api-openapi.yml
- filename: plith-ai-infrastructure-api-openapi.yml
  format: yaml
  label: Plith Infrastructure API
  slug: plith-ai-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-infrastructure-api-openapi.yml
- filename: plith-ai-platform-api-openapi.yml
  format: yaml
  label: Plith Platform API
  slug: plith-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-platform-api-openapi.yml
- filename: plith-ai-rigor-api-openapi.yml
  format: yaml
  label: Plith Rigor API
  slug: plith-ai-rigor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plith-ai/openapi/plith-ai-rigor-api-openapi.yml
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
  domain: plith.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 23:08:19 2027 GMT
  host: plith.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plith Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plith, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plith
provider_slug: plith-ai
slug: plith-ai-domain-security
source_filename: plith-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plith.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:08:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plith.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plith-ai/security/plith-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Competitive Analysis
- Code Review
- AI workflow
- Strategy consulting
- Developer Tools
---
