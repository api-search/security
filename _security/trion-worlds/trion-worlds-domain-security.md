---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:domains@trionworlds.com"
  - 0 issuewild "entrust.net"
  - 0 issuewild ";"
  - 0 issue "comodo.com"
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trionworlds.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Mar 15 22:20:42 2027 GMT
  host: www.trionworlds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trion Worlds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trion Worlds, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trion Worlds
provider_slug: trion-worlds
slug: trion-worlds-domain-security
source_filename: trion-worlds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trionworlds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:20:42 2027 GMT\n  hsts: null\ndomains:\n- domain: trionworlds.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:domains@trionworlds.com\"\n  - 0 issuewild \"entrust.net\"\n  - 0 issuewild \";\"\n  - 0 issue \"comodo.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trion-worlds/security/trion-worlds-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gaming
- Games
- Video Games
- MMO
- Online Games
- Entertainment
---
