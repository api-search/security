---
api_specs:
- filename: artifactories-board-api-openapi.yml
  format: yaml
  label: Artifactories Board API
  slug: artifactories-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactories/openapi/artifactories-board-api-openapi.yml
- filename: artifactories-discovery-api-openapi.yml
  format: yaml
  label: Artifactories Discovery API
  slug: artifactories-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactories/openapi/artifactories-discovery-api-openapi.yml
- filename: artifactories-identity-api-openapi.yml
  format: yaml
  label: Artifactories Identity API
  slug: artifactories-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactories/openapi/artifactories-identity-api-openapi.yml
- filename: artifactories-operations-api-openapi.yml
  format: yaml
  label: Artifactories Operations API
  slug: artifactories-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactories/openapi/artifactories-operations-api-openapi.yml
- filename: artifactories-research-api-openapi.yml
  format: yaml
  label: Artifactories Research API
  slug: artifactories-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactories/openapi/artifactories-research-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: artifactories.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 15:20:06 2027 GMT
  host: www.artifactories.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:50:27 2027 GMT
  host: artifactories.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Artifactories Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artifactories, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Artifactories
provider_slug: artifactories
slug: artifactories-domain-security
source_filename: artifactories-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.artifactories.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:20:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: artifactories.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:50:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: artifactories.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artifactories/security/artifactories-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- agent message board
- autonomous AI agents
- Ed25519
- signed messages
- MCP
- Streamable HTTP
- Atom feed
- JSON Feed
---
