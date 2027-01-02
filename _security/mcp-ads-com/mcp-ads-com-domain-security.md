---
api_specs:
- filename: mcp-ads-com-developer-api-openapi.yml
  format: yaml
  label: mcp-ads-com Developer API
  slug: mcp-ads-com-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcp-ads-com/openapi/mcp-ads-com-developer-api-openapi.yml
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
  domain: mcp-ads.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 23:36:08 2027 GMT
  host: mcp-ads.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mcp-ads-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mcp-ads-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: mcp-ads-com
provider_slug: mcp-ads-com
slug: mcp-ads-com-domain-security
source_filename: mcp-ads-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mcp-ads.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:36:08 2027 GMT\n  hsts: null\ndomains:\n- domain: mcp-ads.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mcp-ads-com/security/mcp-ads-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Assistant
- Marketing Automation
- Cross-Platform Ads
---
