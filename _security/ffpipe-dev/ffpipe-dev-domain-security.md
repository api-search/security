---
api_specs:
- filename: ffpipe-dev-discovery-api-openapi.yml
  format: yaml
  label: ffpipe Discovery API
  slug: ffpipe-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffpipe-dev/openapi/ffpipe-dev-discovery-api-openapi.yml
- filename: ffpipe-dev-feedback-api-openapi.yml
  format: yaml
  label: ffpipe Feedback API
  slug: ffpipe-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffpipe-dev/openapi/ffpipe-dev-feedback-api-openapi.yml
- filename: ffpipe-dev-jobs-api-openapi.yml
  format: yaml
  label: ffpipe Jobs API
  slug: ffpipe-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffpipe-dev/openapi/ffpipe-dev-jobs-api-openapi.yml
- filename: ffpipe-dev-mcp-api-openapi.yml
  format: yaml
  label: ffpipe MCP API
  slug: ffpipe-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffpipe-dev/openapi/ffpipe-dev-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ffpipe.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 00:02:54 2027 GMT
  host: ffpipe.dev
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
name: ffpipe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ffpipe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ffpipe
provider_slug: ffpipe-dev
slug: ffpipe-dev-domain-security
source_filename: ffpipe-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ffpipe.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 00:02:54 2027 GMT\n  hsts: false\ndomains:\n- domain: ffpipe.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ffpipe-dev/security/ffpipe-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Media
- Payments
- Video
- Automation
---
