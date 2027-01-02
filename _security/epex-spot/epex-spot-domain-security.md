---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazontrust.com"
  - 0 issue "sectigo.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: epexspot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - miro
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: www.epexspot.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EPEX SPOT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EPEX SPOT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EPEX SPOT
provider_slug: epex-spot
slug: epex-spot-domain-security
source_filename: epex-spot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.epexspot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: epexspot.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epex-spot/security/epex-spot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Day-Ahead Prices
- Electricity
- Energy Markets
- Power Exchange
- Intraday Trading
- Market Data
- Auctions
- Europe
---
