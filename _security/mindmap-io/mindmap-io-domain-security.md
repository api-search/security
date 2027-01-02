---
api_specs:
- filename: mindmap-io-attachments-api-openapi.yml
  format: yaml
  label: mindmap.io Attachments API
  slug: mindmap-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-attachments-api-openapi.yml
- filename: mindmap-io-feedback-api-openapi.yml
  format: yaml
  label: mindmap.io Feedback API
  slug: mindmap-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-feedback-api-openapi.yml
- filename: mindmap-io-generation-api-openapi.yml
  format: yaml
  label: mindmap.io Generation API
  slug: mindmap-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-generation-api-openapi.yml
- filename: mindmap-io-maps-api-openapi.yml
  format: yaml
  label: mindmap.io Maps API
  slug: mindmap-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-maps-api-openapi.yml
- filename: mindmap-io-nodes-api-openapi.yml
  format: yaml
  label: mindmap.io Nodes API
  slug: mindmap-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-nodes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - h2
      target: mindmap.io
    published: true
  dnssec: true
  dnssec_validated: false
  domain: mindmap.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 06:51:50 2027 GMT
  host: mindmap.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mindmap.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mindmap.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: mindmap.io
provider_slug: mindmap-io
slug: mindmap-io-domain-security
source_filename: mindmap-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mindmap.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:51:50 2027 GMT\n  hsts: false\ndomains:\n- domain: mindmap.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: mindmap.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mindmap-io/security/mindmap-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Mind Mapping
- Artificial Intelligence
- Productivity
- MCP
- Agents
- Knowledge Management
---
