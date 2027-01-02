---
api_specs:
- filename: yutori-browsing-api-openapi.yml
  format: yaml
  label: Yutori Browsing API
  slug: yutori-browsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-browsing-api-openapi.yml
- filename: yutori-chat-completions-api-openapi.yml
  format: yaml
  label: Yutori Chat Completions API
  slug: yutori-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-chat-completions-api-openapi.yml
- filename: yutori-health-api-openapi.yml
  format: yaml
  label: Yutori Health API
  slug: yutori-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-health-api-openapi.yml
- filename: yutori-research-api-openapi.yml
  format: yaml
  label: Yutori Research API
  slug: yutori-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-research-api-openapi.yml
- filename: yutori-scouting-api-openapi.yml
  format: yaml
  label: Yutori Scouting API
  slug: yutori-scouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-scouting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yutori.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: yutori.com
  https: false
  https_record:
    present: false
- host: docs.yutori.com
  https: false
  https_record:
    present: false
- host: api.yutori.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yutori Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yutori, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yutori
provider_slug: yutori
slug: yutori-domain-security
source_filename: yutori-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yutori.com\n  https_record:\n    present: false\n  https: false\n- host: docs.yutori.com\n  https_record:\n    present: false\n  https: false\n- host: api.yutori.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: yutori.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yutori/security/yutori-domain-security.yml
summary_line: DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Browser Automation
- Web Monitoring
- Research
- MCP
- LLM
- Foundation Models
---
