---
api_specs:
- filename: scidrawai-com-flowcharts-api-openapi.yml
  format: yaml
  label: SciDraw AI Flowcharts API
  slug: scidrawai-com-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-flowcharts-api-openapi.yml
- filename: scidrawai-com-lab-templates-api-openapi.yml
  format: yaml
  label: SciDraw AI Lab Templates API
  slug: scidrawai-com-lab-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-lab-templates-api-openapi.yml
- filename: scidrawai-com-mcp-api-openapi.yml
  format: yaml
  label: SciDraw AI MCP API
  slug: scidrawai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-mcp-api-openapi.yml
- filename: scidrawai-com-publishing-specs-api-openapi.yml
  format: yaml
  label: SciDraw AI Publishing Specs API
  slug: scidrawai-com-publishing-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-publishing-specs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scidrawai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 04:14:18 2027 GMT
  host: scidrawai.com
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
name: SciDraw AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SciDraw AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SciDraw AI
provider_slug: scidrawai-com
slug: scidrawai-com-domain-security
source_filename: scidrawai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scidrawai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:14:18 2027 GMT\n  hsts: false\ndomains:\n- domain: scidrawai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scidrawai-com/security/scidrawai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Scientific Drawing
- AI Illustration
- Research Figures
- Vector Export
---
