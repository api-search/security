---
api_specs:
- filename: simplifyd-systems-ai-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Computer Control API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ai-openapi-generated.yml
- filename: simplifyd-systems-api-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud HTTP API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-api-openapi-generated.yml
- filename: simplifyd-systems-ui-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Static Sites and Buckets API
  slug: ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ui-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplifyd.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 18:59:14 2027 GMT
  host: simplifyd.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Simplifyd Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simplifyd Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Simplifyd Systems
provider_slug: simplifyd-systems
slug: simplifyd-systems-domain-security
source_filename: simplifyd-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplifyd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:59:14 2027 GMT\n  hsts: false\ndomains:\n- domain: simplifyd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplifyd-systems/security/simplifyd-systems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud Hosting
- Containers
- Database
- Object Storage
- Zero Rating
- Nigeria
- Africa
- Developer Platform
- MCP
---
