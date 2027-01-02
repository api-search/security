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
  domain: genie-us-software.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 08:17:18 2027 GMT
  host: www.genie-us-software.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Genie-us Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genie-us Software, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Genie-us Software
provider_slug: genie-us-software-com
slug: genie-us-software-com-domain-security
source_filename: genie-us-software-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.genie-us-software.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:17:18 2027 GMT\n  hsts: false\ndomains:\n- domain: genie-us-software.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genie-us-software-com/security/genie-us-software-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Governance
- AI Agents
- Agent Skills
- A2A
- Machine Commerce
- Software Licensing
---
