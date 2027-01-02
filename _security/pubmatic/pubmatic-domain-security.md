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
  domain: pubmatic.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: pubmatic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 20:38:09 2027 GMT
  host: mcp.pubmatic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PubMatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubMatic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PubMatic
provider_slug: pubmatic
slug: pubmatic-domain-security
source_filename: pubmatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pubmatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.pubmatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  5 20:38:09 2027 GMT\n  hsts: null\ndomains:\n- domain: pubmatic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubmatic/security/pubmatic-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- AdTech
- Programmatic Advertising
- Supply Side Platform
- Header Bidding
- Open Wrap
- Prebid
- OpenRTB
- Connected TV
- CTV
- Mobile Advertising
- Commerce Media
- Retail Media
- Identity
- Curation
- Auction Packages
- AI Agents
---
