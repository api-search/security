---
api_specs:
- filename: swagger-ui
  format: yaml
  label: System Initiative Public API
  slug: system-initiative-public-api
  spec_type: OpenAPI
  url: https://api.systeminit.com/swagger-ui
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: systeminit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- host: www.systeminit.com
  https: false
  https_record:
    present: false
- host: docs.systeminit.com
  https: false
  https_record:
    present: false
- host: api.systeminit.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: System Initiative Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for System Initiative, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: System Initiative
provider_slug: system-initiative
slug: system-initiative-domain-security
source_filename: system-initiative-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.systeminit.com\n  https_record:\n    present: false\n  https: false\n- host: docs.systeminit.com\n  https_record:\n    present: false\n  https: false\n- host: api.systeminit.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: systeminit.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/system-initiative/security/system-initiative-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Developer Tools
- Infrastructure Automation
- DevOps
- Infrastructure as Code
- AI Agents
- Cloud
- MCP
---
