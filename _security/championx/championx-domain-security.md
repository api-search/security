---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "comodoca.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:domains@championx.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: championx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - globalsign
hosts:
- cert_expires: Mar 15 17:13:51 2027 GMT
  host: www.championx.com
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
name: ChampionX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChampionX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ChampionX
provider_slug: championx
slug: championx-domain-security
source_filename: championx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.championx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 17:13:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: championx.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:domains@championx.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/championx/security/championx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Oil and Gas
- Oilfield Services
- Chemical Technologies
- Industrial
---
