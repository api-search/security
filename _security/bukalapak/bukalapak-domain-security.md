---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bukalapak.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jun 11 05:31:19 2027 GMT
  host: bukalapak.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 05:31:19 2027 GMT
  host: api.bukalapak.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bukalapak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bukalapak, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bukalapak
provider_slug: bukalapak
slug: bukalapak-domain-security
source_filename: bukalapak-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bukalapak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:31:19 2027 GMT\n  hsts: null\n- host: api.bukalapak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:31:19 2027 GMT\n  hsts: null\ndomains:\n- domain: bukalapak.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/bukalapak/security/bukalapak-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Retail
- Indonesia
- Southeast Asia
- Payments
- OAuth
- Authentication
---
