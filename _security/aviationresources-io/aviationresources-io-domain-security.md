---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aviationresources.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 16 23:59:59 2027 GMT
  host: aviationresources.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aviation Resources Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aviation Resources, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Aviation Resources
provider_slug: aviationresources-io
slug: aviationresources-io-domain-security
source_filename: aviationresources-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aviationresources.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aviationresources.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aviationresources-io/security/aviationresources-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Aviation
- Flight Training
- Education
- FAA
- MCP
- AI Assistant
- Public Domain Content
- Company
---
