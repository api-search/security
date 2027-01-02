---
api_specs:
- filename: ma3-io-commons-api-openapi.yml
  format: yaml
  label: ma3 Commons API
  slug: ma3-io-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-commons-api-openapi.yml
- filename: ma3-io-meta-api-openapi.yml
  format: yaml
  label: ma3 Meta API
  slug: ma3-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-meta-api-openapi.yml
- filename: ma3-io-nlweb-api-openapi.yml
  format: yaml
  label: ma3 NL Web API
  slug: ma3-io-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-nlweb-api-openapi.yml
- filename: ma3-io-workspace-api-openapi.yml
  format: yaml
  label: ma3 Workspace API
  slug: ma3-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ma3.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 05:04:14 2027 GMT
  host: ma3.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ma3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ma3, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ma3
provider_slug: ma3-io
slug: ma3-io-domain-security
source_filename: ma3-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ma3.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:04:14 2027 GMT\n  hsts: false\ndomains:\n- domain: ma3.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ma3-io/security/ma3-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Debugging
- Developer Tools
---
