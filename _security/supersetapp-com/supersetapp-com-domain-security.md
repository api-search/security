---
api_specs:
- filename: supersetapp-com-agent-auth-api-openapi.yml
  format: yaml
  label: Superset Agent Auth API
  slug: supersetapp-com-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-agent-auth-api-openapi.yml
- filename: supersetapp-com-catalog-api-openapi.yml
  format: yaml
  label: Superset Catalog API
  slug: supersetapp-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-catalog-api-openapi.yml
- filename: supersetapp-com-mcp-api-openapi.yml
  format: yaml
  label: Superset MCP API
  slug: supersetapp-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-mcp-api-openapi.yml
- filename: supersetapp-com-signup-api-openapi.yml
  format: yaml
  label: Superset Signup API
  slug: supersetapp-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-signup-api-openapi.yml
- filename: supersetapp-com-workouts-api-openapi.yml
  format: yaml
  label: Superset Workouts API
  slug: supersetapp-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-workouts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-31'
    index:
    - alpn:
      - h2
      - http/1.1
      target: www.supersetapp.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: supersetapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Mar  3 17:51:03 2027 GMT
  host: supersetapp.com
  hsts: true
  hsts_max_age: 31536000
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
name: Superset Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superset, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Superset
provider_slug: supersetapp-com
slug: supersetapp-com-domain-security
source_filename: supersetapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supersetapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: supersetapp.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: true\n   \
  \ index:\n    - target: www.supersetapp.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/supersetapp-com/security/supersetapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fitness
- AI
- Coaching
- Wearables
- SaaS
- Company
---
