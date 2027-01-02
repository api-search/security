---
api_specs:
- filename: sojo-industries-chat-api-openapi.yml
  format: yaml
  label: Sojo Industries Chat API
  slug: sojo-industries-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sojo-industries/openapi/sojo-industries-chat-api-openapi.yml
- filename: sojo-industries-conversations-api-openapi.yml
  format: yaml
  label: Sojo Industries Conversations API
  slug: sojo-industries-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sojo-industries/openapi/sojo-industries-conversations-api-openapi.yml
- filename: sojo-industries-files-api-openapi.yml
  format: yaml
  label: Sojo Industries Files API
  slug: sojo-industries-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sojo-industries/openapi/sojo-industries-files-api-openapi.yml
- filename: sojo-industries-health-api-openapi.yml
  format: yaml
  label: Sojo Industries Health API
  slug: sojo-industries-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sojo-industries/openapi/sojo-industries-health-api-openapi.yml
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
  domain: sojoindustries.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sojoshield.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 03:56:14 2027 GMT
  host: www.sojoindustries.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 10 23:59:59 2027 GMT
  host: api.sojoshield.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: sojoshield.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sojo Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sojo Industries, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sojo Industries
provider_slug: sojo-industries
slug: sojo-industries-domain-security
source_filename: sojo-industries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sojoindustries.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:56:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sojoshield.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\n- host: sojoshield.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sojoindustries.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: sojoshield.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sojo-industries/security/sojo-industries-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Supply Chain
- Traceability
- Food and Beverage
- Manufacturing
- Logistics
- Packaging
- Industrial Automation
- Blockchain
- Artificial Intelligence
- MCP
---
