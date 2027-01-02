---
api_specs:
- filename: vixdeo-com-channels-api-openapi.yml
  format: yaml
  label: Vixdeo Channels API
  slug: vixdeo-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-channels-api-openapi.yml
- filename: vixdeo-com-mcp-api-openapi.yml
  format: yaml
  label: Vixdeo MCP API
  slug: vixdeo-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-mcp-api-openapi.yml
- filename: vixdeo-com-productions-api-openapi.yml
  format: yaml
  label: Vixdeo Productions API
  slug: vixdeo-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-productions-api-openapi.yml
- filename: vixdeo-com-usage-api-openapi.yml
  format: yaml
  label: Vixdeo Usage API
  slug: vixdeo-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-usage-api-openapi.yml
- filename: vixdeo-com-webhooks-api-openapi.yml
  format: yaml
  label: Vixdeo Webhooks API
  slug: vixdeo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vixdeo-com/openapi/vixdeo-com-webhooks-api-openapi.yml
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
  domain: vixdeo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 29 05:35:35 2027 GMT
  host: vixdeo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vixdeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vixdeo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vixdeo
provider_slug: vixdeo-com
slug: vixdeo-com-domain-security
source_filename: vixdeo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vixdeo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:35:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vixdeo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vixdeo-com/security/vixdeo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Editorial
- Platform
---
