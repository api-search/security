---
api_specs:
- filename: piyora-io-listings-api-openapi.yml
  format: yaml
  label: Piyora Listings API
  slug: piyora-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piyora-io/openapi/piyora-io-listings-api-openapi.yml
- filename: piyora-io-tools-api-openapi.yml
  format: yaml
  label: Piyora Tools API
  slug: piyora-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piyora-io/openapi/piyora-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: piyora.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 08:43:13 2027 GMT
  host: piyora.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Piyora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Piyora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Piyora
provider_slug: piyora-io
slug: piyora-io-domain-security
source_filename: piyora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: piyora.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 08:43:13 2027 GMT\n  hsts: false\ndomains:\n- domain: piyora.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piyora-io/security/piyora-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- E-Commerce
- Classifieds
- AI Agents
- MCP
- Listings
- Search
---
