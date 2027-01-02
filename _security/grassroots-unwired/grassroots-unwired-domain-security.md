---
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
  domain: grassrootsunwired.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: www.grassrootsunwired.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grassroots Unwired Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grassroots Unwired, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Grassroots Unwired
provider_slug: grassroots-unwired
slug: grassroots-unwired-domain-security
source_filename: grassroots-unwired-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grassrootsunwired.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: grassrootsunwired.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grassroots-unwired/security/grassroots-unwired-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fundraising
- Non-Profit
- Political Campaigns
- Canvassing
- Advocacy
- Field Organizing
- Peer-to-Peer Texting
- Event Management
- Mobile
---
