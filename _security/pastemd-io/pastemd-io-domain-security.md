---
api_specs:
- filename: pastemd-io-openapi-generated.yml
  format: yaml
  label: PasteMD REST API
  slug: pastemd-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pastemd-io/openapi/_ae-authored/pastemd-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pastemd.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 03:44:17 2027 GMT
  host: pastemd.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PasteMD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PasteMD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PasteMD
provider_slug: pastemd-io
slug: pastemd-io-domain-security
source_filename: pastemd-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pastemd.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:44:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pastemd.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pastemd-io/security/pastemd-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Markdown
- Documents
- Document Sharing
- Collaboration
- MCP
- Artificial Intelligence
- Developer Tools
---
