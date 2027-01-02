---
api_specs:
- filename: caption-sh-antigravity-md-api-openapi.yml
  format: yaml
  label: caption-sh Antigravity.md API
  slug: caption-sh-antigravity-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-antigravity-md-api-openapi.yml
- filename: caption-sh-chatgpt-md-api-openapi.yml
  format: yaml
  label: caption-sh Chatgpt.md API
  slug: caption-sh-chatgpt-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-chatgpt-md-api-openapi.yml
- filename: caption-sh-claude-md-api-openapi.yml
  format: yaml
  label: caption-sh Claude.md API
  slug: caption-sh-claude-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-claude-md-api-openapi.yml
- filename: caption-sh-codex-md-api-openapi.yml
  format: yaml
  label: caption-sh Codex.md API
  slug: caption-sh-codex-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-codex-md-api-openapi.yml
- filename: caption-sh-cursor-md-api-openapi.yml
  format: yaml
  label: caption-sh Cursor.md API
  slug: caption-sh-cursor-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-cursor-md-api-openapi.yml
- filename: caption-sh-index-md-api-openapi.yml
  format: yaml
  label: caption-sh Index.md API
  slug: caption-sh-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-index-md-api-openapi.yml
- filename: caption-sh-install-sh-api-openapi.yml
  format: yaml
  label: caption-sh Install.sh API
  slug: caption-sh-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-install-sh-api-openapi.yml
- filename: caption-sh-mcp-api-openapi.yml
  format: yaml
  label: caption-sh MCP API
  slug: caption-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-mcp-api-openapi.yml
- filename: caption-sh-pricing-md-api-openapi.yml
  format: yaml
  label: caption-sh Pricing.md API
  slug: caption-sh-pricing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-pricing-md-api-openapi.yml
- filename: caption-sh-use-lazyweb-md-api-openapi.yml
  format: yaml
  label: caption-sh Use Lazyweb.md API
  slug: caption-sh-use-lazyweb-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-use-lazyweb-md-api-openapi.yml
- filename: caption-sh-well-known-api-openapi.yml
  format: yaml
  label: caption-sh .well Known API
  slug: caption-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caption-sh/openapi/caption-sh-well-known-api-openapi.yml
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
  domain: caption.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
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
- cert_expires: Mar  7 23:40:58 2027 GMT
  host: caption.sh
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
name: caption-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for caption-sh, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: caption-sh
provider_slug: caption-sh
slug: caption-sh-domain-security
source_filename: caption-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caption.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:40:58 2027 GMT\n  hsts: null\n- host: www.lazyweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:14:11 2027 GMT\n  hsts: false\ndomains:\n- domain: caption.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lazyweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caption-sh/security/caption-sh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Captions
- Automation
---
