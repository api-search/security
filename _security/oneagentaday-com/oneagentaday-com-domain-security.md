---
api_specs:
- filename: oneagentaday-com-api-openapi.json
  format: json
  label: One Agent a Day Api API
  slug: one-agent-a-day-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oneagentaday-com/openapi/_original/oneagentaday-com-api-openapi.json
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
  domain: oneagentaday.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 21:44:04 2027 GMT
  host: www.oneagentaday.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:17:56 2027 GMT
  host: oneagentaday.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: One Agent a Day Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for One Agent a Day, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: One Agent a Day
provider_slug: oneagentaday-com
slug: oneagentaday-com-domain-security
source_filename: oneagentaday-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oneagentaday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 21:44:04 2027 GMT\n  hsts: false\n- host: oneagentaday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:17:56 2027 GMT\n  hsts: false\ndomains:\n- domain: oneagentaday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oneagentaday-com/security/oneagentaday-com-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Agents
- Productivity
- Personal Finance
- Learning
- Coding
- Marketing
- Gaming
- Streaming
---
