---
api_specs:
- filename: agentdrive-sh-openapi-generated.yml
  format: yaml
  label: AgentDrive API
  slug: agentdrive-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrive-sh/openapi/_ae-authored/agentdrive-sh-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: agentdrive.sh
    published: true
  dnssec: true
  dnssec_validated: true
  domain: agentdrive.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:22:17 2027 GMT
  host: agentdrive.sh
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
- cert_expires: Feb 15 09:22:17 2027 GMT
  host: api.agentdrive.sh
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
- cert_expires: Feb  7 20:32:14 2027 GMT
  host: app.agentdrive.sh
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AgentDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentDrive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AgentDrive
provider_slug: agentdrive-sh
slug: agentdrive-sh-domain-security
source_filename: agentdrive-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentdrive.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:22:17 2027 GMT\n  hsts: false\n- host: api.agentdrive.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:22:17 2027 GMT\n  hsts: false\n- host: app.agentdrive.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:32:14 2027 GMT\n  hsts: false\ndomains:\n- domain: agentdrive.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: agentdrive.sh\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/agentdrive-sh/security/agentdrive-sh-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Agent Drive
- Artificial Intelligence
- Multi-Agent
- Workspace
- Memory
- MCP
---
