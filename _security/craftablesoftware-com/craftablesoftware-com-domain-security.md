---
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
  domain: craftablesoftware.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: craftablesoftware.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mcp.craftablesoftware.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: craftable software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for craftable software, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: craftable software
provider_slug: craftablesoftware-com
slug: craftablesoftware-com-domain-security
source_filename: craftablesoftware-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craftablesoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.craftablesoftware.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: craftablesoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craftablesoftware-com/security/craftablesoftware-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Software Development
- Artificial Intelligence
- Consulting
- Legacy Modernization
- MCP
- Portugal
---
