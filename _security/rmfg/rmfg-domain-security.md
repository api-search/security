---
api_specs:
- filename: rmfg-agent-auth-api-openapi.yml
  format: yaml
  label: RMFG Agent Auth API
  slug: rmfg-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-auth-api-openapi.yml
- filename: rmfg-agent-projects-api-openapi.yml
  format: yaml
  label: RMFG Agent projects API
  slug: rmfg-agent-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-projects-api-openapi.yml
- filename: rmfg-checkout-api-openapi.yml
  format: yaml
  label: RMFG Checkout API
  slug: rmfg-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-checkout-api-openapi.yml
- filename: rmfg-design-uploads-api-openapi.yml
  format: yaml
  label: RMFG Design uploads API
  slug: rmfg-design-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-design-uploads-api-openapi.yml
- filename: rmfg-designs-api-openapi.yml
  format: yaml
  label: RMFG Designs API
  slug: rmfg-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-designs-api-openapi.yml
- filename: rmfg-feedback-api-openapi.yml
  format: yaml
  label: RMFG Feedback API
  slug: rmfg-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-feedback-api-openapi.yml
- filename: rmfg-images-api-openapi.yml
  format: yaml
  label: RMFG Images API
  slug: rmfg-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-images-api-openapi.yml
- filename: rmfg-manufacturing-v1-api-openapi.yml
  format: yaml
  label: RMFG Manufacturing V1 API
  slug: rmfg-manufacturing-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-manufacturing-v1-api-openapi.yml
- filename: rmfg-materials-api-openapi.yml
  format: yaml
  label: RMFG Materials API
  slug: rmfg-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-materials-api-openapi.yml
- filename: rmfg-quotes-api-openapi.yml
  format: yaml
  label: RMFG Quotes API
  slug: rmfg-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-quotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rmfg.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 15:48:18 2027 GMT
  host: www.rmfg.com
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
name: RMFG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RMFG, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RMFG
provider_slug: rmfg
slug: rmfg-domain-security
source_filename: rmfg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rmfg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:48:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rmfg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rmfg/security/rmfg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Manufacturing
- Sheet Metal
- Laser Cutting
- CAD
- Quoting
- MCP
- AI Agents
- Fabrication
---
