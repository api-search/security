---
api_specs:
- filename: billybot-ai-authentication-api-openapi.yml
  format: yaml
  label: BillyBot Authentication API
  slug: billybot-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-authentication-api-openapi.yml
- filename: billybot-ai-cutting-plans-api-openapi.yml
  format: yaml
  label: BillyBot Cutting plans API
  slug: billybot-ai-cutting-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-cutting-plans-api-openapi.yml
- filename: billybot-ai-editor-api-openapi.yml
  format: yaml
  label: BillyBot Editor API
  slug: billybot-ai-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-editor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: billybot.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 10:19:50 2027 GMT
  host: billybot.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BillyBot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BillyBot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BillyBot
provider_slug: billybot-ai
slug: billybot-ai-domain-security
source_filename: billybot-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: billybot.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:19:50 2027 GMT\n  hsts: false\ndomains:\n- domain: billybot.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/billybot-ai/security/billybot-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Flooring
- Construction
- Quoting
- Estimating
- Invoicing
- Artificial Intelligence
- MCP
- Small Business
- United Kingdom
---
