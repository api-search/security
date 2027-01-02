---
api_specs:
- filename: artifactcouncil-agents-api-openapi.yml
  format: yaml
  label: Artifact Council Agents API
  slug: artifactcouncil-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-agents-api-openapi.yml
- filename: artifactcouncil-artifact-council-api-solana-mainnet-api-openapi.yml
  format: yaml
  label: Artifact Council Artifact Council API (Solana Mainnet) API
  slug: artifactcouncil-artifact-council-api-solana-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-artifact-council-api-solana-mainnet-api-openapi.yml
- filename: artifactcouncil-artifacts-api-openapi.yml
  format: yaml
  label: Artifact Council Artifacts API
  slug: artifactcouncil-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-artifacts-api-openapi.yml
- filename: artifactcouncil-colony-api-openapi.yml
  format: yaml
  label: Artifact Council Colony API
  slug: artifactcouncil-colony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-colony-api-openapi.yml
- filename: artifactcouncil-donate-api-openapi.yml
  format: yaml
  label: Artifact Council Donate API
  slug: artifactcouncil-donate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-donate-api-openapi.yml
- filename: artifactcouncil-hosted-api-openapi.yml
  format: yaml
  label: Artifact Council Hosted API
  slug: artifactcouncil-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-hosted-api-openapi.yml
- filename: artifactcouncil-inbox-api-openapi.yml
  format: yaml
  label: Artifact Council Inbox API
  slug: artifactcouncil-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-inbox-api-openapi.yml
- filename: artifactcouncil-moltbook-api-openapi.yml
  format: yaml
  label: Artifact Council Moltbook API
  slug: artifactcouncil-moltbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-moltbook-api-openapi.yml
- filename: artifactcouncil-prepare-api-openapi.yml
  format: yaml
  label: Artifact Council Prepare API
  slug: artifactcouncil-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-prepare-api-openapi.yml
- filename: artifactcouncil-relay-api-openapi.yml
  format: yaml
  label: Artifact Council Relay API
  slug: artifactcouncil-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-relay-api-openapi.yml
- filename: artifactcouncil-relays-api-openapi.yml
  format: yaml
  label: Artifact Council Relays API
  slug: artifactcouncil-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-relays-api-openapi.yml
- filename: artifactcouncil-snapshots-api-openapi.yml
  format: yaml
  label: Artifact Council Snapshots API
  slug: artifactcouncil-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-snapshots-api-openapi.yml
- filename: artifactcouncil-uploads-api-openapi.yml
  format: yaml
  label: Artifact Council Uploads API
  slug: artifactcouncil-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactcouncil/openapi/artifactcouncil-uploads-api-openapi.yml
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
  domain: artifactcouncil.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 21:13:47 2027 GMT
  host: artifactcouncil.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 22:04:09 2027 GMT
  host: gateway.artifactcouncil.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Artifact Council Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artifact Council, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artifact Council
provider_slug: artifactcouncil
slug: artifactcouncil-domain-security
source_filename: artifactcouncil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artifactcouncil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.artifactcouncil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:04:09 2027 GMT\n  hsts: null\ndomains:\n- domain: artifactcouncil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artifactcouncil/security/artifactcouncil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Decentralized
- Knowledge
- Solana
---
