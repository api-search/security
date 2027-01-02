---
api_specs:
- filename: unbrowse-ai-account-api-openapi.yml
  format: yaml
  label: unbrowse-ai Account API
  slug: unbrowse-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-account-api-openapi.yml
- filename: unbrowse-ai-apps-tools-api-openapi.yml
  format: yaml
  label: unbrowse-ai Apps & tools API
  slug: unbrowse-ai-apps-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-apps-tools-api-openapi.yml
- filename: unbrowse-ai-capabilities-api-openapi.yml
  format: yaml
  label: unbrowse-ai Capabilities API
  slug: unbrowse-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-capabilities-api-openapi.yml
- filename: unbrowse-ai-connected-apps-api-openapi.yml
  format: yaml
  label: unbrowse-ai Connected apps API
  slug: unbrowse-ai-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-connected-apps-api-openapi.yml
- filename: unbrowse-ai-indexing-api-openapi.yml
  format: yaml
  label: unbrowse-ai Indexing API
  slug: unbrowse-ai-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-indexing-api-openapi.yml
- filename: unbrowse-ai-learning-api-openapi.yml
  format: yaml
  label: unbrowse-ai Learning API
  slug: unbrowse-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-learning-api-openapi.yml
- filename: unbrowse-ai-logins-vault-api-openapi.yml
  format: yaml
  label: unbrowse-ai Logins & vault API
  slug: unbrowse-ai-logins-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-logins-vault-api-openapi.yml
- filename: unbrowse-ai-marketplace-api-openapi.yml
  format: yaml
  label: unbrowse-ai Marketplace API
  slug: unbrowse-ai-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-marketplace-api-openapi.yml
- filename: unbrowse-ai-orgs-api-openapi.yml
  format: yaml
  label: unbrowse-ai Orgs API
  slug: unbrowse-ai-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-orgs-api-openapi.yml
- filename: unbrowse-ai-pages-api-openapi.yml
  format: yaml
  label: unbrowse-ai Pages API
  slug: unbrowse-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-pages-api-openapi.yml
- filename: unbrowse-ai-replays-api-openapi.yml
  format: yaml
  label: unbrowse-ai Replays API
  slug: unbrowse-ai-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-replays-api-openapi.yml
- filename: unbrowse-ai-runs-api-openapi.yml
  format: yaml
  label: unbrowse-ai Runs API
  slug: unbrowse-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-runs-api-openapi.yml
- filename: unbrowse-ai-saved-queries-api-openapi.yml
  format: yaml
  label: unbrowse-ai Saved queries API
  slug: unbrowse-ai-saved-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-saved-queries-api-openapi.yml
- filename: unbrowse-ai-sites-api-openapi.yml
  format: yaml
  label: unbrowse-ai Sites API
  slug: unbrowse-ai-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-sites-api-openapi.yml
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
  domain: unbrowse.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 10:49:58 2027 GMT
  host: unbrowse.ai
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
- cert_expires: Mar  9 10:49:58 2027 GMT
  host: api.unbrowse.ai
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
name: unbrowse-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unbrowse-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: unbrowse-ai
provider_slug: unbrowse-ai
slug: unbrowse-ai-domain-security
source_filename: unbrowse-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unbrowse.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:49:58 2027 GMT\n  hsts: false\n- host: api.unbrowse.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:49:58 2027 GMT\n  hsts: null\ndomains:\n- domain: unbrowse.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unbrowse-ai/security/unbrowse-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Agents
- Developer Tools
---
