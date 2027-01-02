---
api_specs:
- filename: lazyweb-com-antigravity-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Antigravity.md API
  slug: lazyweb-com-antigravity-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-antigravity-md-api-openapi.yml
- filename: lazyweb-com-chatgpt-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Chatgpt.md API
  slug: lazyweb-com-chatgpt-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-chatgpt-md-api-openapi.yml
- filename: lazyweb-com-claude-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Claude.md API
  slug: lazyweb-com-claude-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-claude-md-api-openapi.yml
- filename: lazyweb-com-codex-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Codex.md API
  slug: lazyweb-com-codex-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-codex-md-api-openapi.yml
- filename: lazyweb-com-cursor-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Cursor.md API
  slug: lazyweb-com-cursor-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-cursor-md-api-openapi.yml
- filename: lazyweb-com-index-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Index.md API
  slug: lazyweb-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-index-md-api-openapi.yml
- filename: lazyweb-com-install-sh-api-openapi.yml
  format: yaml
  label: lazyweb-com Install.sh API
  slug: lazyweb-com-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-install-sh-api-openapi.yml
- filename: lazyweb-com-mcp-api-openapi.yml
  format: yaml
  label: lazyweb-com MCP API
  slug: lazyweb-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-mcp-api-openapi.yml
- filename: lazyweb-com-pricing-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Pricing.md API
  slug: lazyweb-com-pricing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-pricing-md-api-openapi.yml
- filename: lazyweb-com-use-lazyweb-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Use Lazyweb.md API
  slug: lazyweb-com-use-lazyweb-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-use-lazyweb-md-api-openapi.yml
- filename: lazyweb-com-well-known-api-openapi.yml
  format: yaml
  label: lazyweb-com .well Known API
  slug: lazyweb-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-well-known-api-openapi.yml
- filename: lazyweb-com-public-api-openapi.yml
  format: yaml
  label: lazyweb-com Public API
  slug: lazyweb-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-public-api-openapi.yml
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
  domain: lazyweb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  3 19:23:52 2027 GMT
  host: lazyweb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 05:14:11 2027 GMT
  host: www.lazyweb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: lazyweb-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lazyweb-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: lazyweb-com
provider_slug: lazyweb-com
slug: lazyweb-com-domain-security
source_filename: lazyweb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lazyweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 19:23:52 2027 GMT\n  hsts: false\n- host: www.lazyweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:14:11 2027 GMT\n  hsts: false\ndomains:\n- domain: lazyweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lazyweb-com/security/lazyweb-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Software-as-a-Service
- Growth
- Artificial Intelligence
- No-Code
---
