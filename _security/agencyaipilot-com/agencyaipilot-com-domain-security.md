---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agencyaipilot.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 02:50:44 2027 GMT
  host: agencyaipilot.com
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
name: AgencyAIPilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgencyAIPilot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: AgencyAIPilot
provider_slug: agencyaipilot-com
slug: agencyaipilot-com-domain-security
source_filename: agencyaipilot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agencyaipilot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:50:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agencyaipilot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agencyaipilot-com/security/agencyaipilot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- A2A
- Marketing Automation
- Content Generation
- Analytics
- Agencies
- JSON-RPC
---
