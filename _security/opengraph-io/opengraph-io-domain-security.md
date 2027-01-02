---
api_specs:
- filename: opengraph-io-api-openapi-generated.yml
  format: yaml
  label: OpenGraph.io API
  slug: opengraph-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengraph-io/openapi/_ae-authored/opengraph-io-api-openapi-generated.yml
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
  domain: opengraph.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 15:34:47 2027 GMT
  host: opengraph.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenGraph.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenGraph.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenGraph.io
provider_slug: opengraph-io
slug: opengraph-io-domain-security
source_filename: opengraph-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opengraph.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:34:47 2027 GMT\n  hsts: false\ndomains:\n- domain: opengraph.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opengraph-io/security/opengraph-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Open Graph
- Link Previews
- Web Scraping
- Screenshots
- Markdown
- MCP
- Metadata
- oEmbed
- Web Data
---
