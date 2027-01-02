---
api_specs:
- filename: getlinkintel-com-api-openapi.json
  format: json
  label: LinkIntel API API
  slug: linkintel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlinkintel-com/openapi/_original/getlinkintel-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.getlinkintel.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: getlinkintel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 05:57:54 2027 GMT
  host: getlinkintel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 02:18:46 2027 GMT
  host: www.getlinkintel.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LinkIntel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinkIntel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LinkIntel
provider_slug: getlinkintel-com
slug: getlinkintel-com-domain-security
source_filename: getlinkintel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getlinkintel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 05:57:54 2027 GMT\n  hsts: false\n- host: www.getlinkintel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:18:46 2027 GMT\n  hsts: false\ndomains:\n- domain: getlinkintel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.getlinkintel.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/getlinkintel-com/security/getlinkintel-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- MCP
- Content
- Analytics
---
