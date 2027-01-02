---
api_specs:
- filename: unplain-io-discovery-api-openapi.yml
  format: yaml
  label: unplain-io Discovery API
  slug: unplain-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unplain-io/openapi/unplain-io-discovery-api-openapi.yml
- filename: unplain-io-feature-requests-api-openapi.yml
  format: yaml
  label: unplain-io Feature requests API
  slug: unplain-io-feature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unplain-io/openapi/unplain-io-feature-requests-api-openapi.yml
- filename: unplain-io-mcp-api-openapi.yml
  format: yaml
  label: unplain-io MCP API
  slug: unplain-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unplain-io/openapi/unplain-io-mcp-api-openapi.yml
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
  domain: unplain.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 16:04:57 2027 GMT
  host: unplain.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 22:27:18 2027 GMT
  host: app.unplain.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: unplain-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unplain-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: unplain-io
provider_slug: unplain-io
slug: unplain-io-domain-security
source_filename: unplain-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unplain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:04:57 2027 GMT\n  hsts: false\n- host: app.unplain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 22:27:18 2027 GMT\n  hsts: false\ndomains:\n- domain: unplain.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unplain-io/security/unplain-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- PDF
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
