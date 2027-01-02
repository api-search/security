---
api_specs:
- filename: askbeam-io-agents-api-openapi.yml
  format: yaml
  label: Beam Agents API
  slug: askbeam-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-agents-api-openapi.yml
- filename: askbeam-io-chat-api-openapi.yml
  format: yaml
  label: Beam Chat API
  slug: askbeam-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-chat-api-openapi.yml
- filename: askbeam-io-embeddings-api-openapi.yml
  format: yaml
  label: Beam Embeddings API
  slug: askbeam-io-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-embeddings-api-openapi.yml
- filename: askbeam-io-knowledge-api-openapi.yml
  format: yaml
  label: Beam Knowledge API
  slug: askbeam-io-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-knowledge-api-openapi.yml
- filename: askbeam-io-me-api-openapi.yml
  format: yaml
  label: Beam Me API
  slug: askbeam-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-me-api-openapi.yml
- filename: askbeam-io-skills-api-openapi.yml
  format: yaml
  label: Beam Skills API
  slug: askbeam-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askbeam-io/openapi/askbeam-io-skills-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askbeam.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 19:02:42 2027 GMT
  host: askbeam.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Beam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Beam
provider_slug: askbeam-io
slug: askbeam-io-domain-security
source_filename: askbeam-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askbeam.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:02:42 2027 GMT\n  hsts: false\ndomains:\n- domain: askbeam.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askbeam-io/security/askbeam-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- AI Agents
- Chat
- Knowledge Management
- MCP
- Workflows
- Embeddings
- Enterprise Search
---
