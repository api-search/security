---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: waiwiser.com
  spf: false
hosts:
- cert_expires: Jan 10 06:30:10 2027 GMT
  host: agentkey.waiwiser.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgentKey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentKey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: AgentKey
provider_slug: agentkey-waiwiser-com
slug: agentkey-waiwiser-com-domain-security
source_filename: agentkey-waiwiser-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentkey.waiwiser.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 06:30:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: waiwiser.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentkey-waiwiser-com/security/agentkey-waiwiser-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Credentials
- Password Management
- Authentication
- Browser Automation
- MCP
- Security
---
