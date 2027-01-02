---
api_specs:
- filename: longwatch-dev-mcp-api-openapi.yml
  format: yaml
  label: longwatch-dev MCP API
  slug: longwatch-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/longwatch-dev/openapi/longwatch-dev-mcp-api-openapi.yml
- filename: longwatch-dev-website-monitoring-api-openapi.yml
  format: yaml
  label: longwatch-dev website monitoring API
  slug: longwatch-dev-website-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/longwatch-dev/openapi/longwatch-dev-website-monitoring-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: longwatch.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 04:02:24 2027 GMT
  host: longwatch.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.longwatch.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: longwatch-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for longwatch-dev, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: longwatch-dev
provider_slug: longwatch-dev
slug: longwatch-dev-domain-security
source_filename: longwatch-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: longwatch.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 04:02:24 2027 GMT\n  hsts: false\n- host: api.longwatch.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: longwatch.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/longwatch-dev/security/longwatch-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Monitoring
- Artificial Intelligence
- Web
- Finance
---
