---
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:abuse@nordnet.se"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild ";"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nordnet.se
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
  - miro
hosts:
- cert_expires: Jan 26 12:56:10 2027 GMT
  host: www.nordnet.se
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
name: Nordnet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nordnet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nordnet
provider_slug: nordnet
slug: nordnet-domain-security
source_filename: nordnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nordnet.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:56:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nordnet.se\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:abuse@nordnet.se\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nordnet/security/nordnet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Brokerage
- Wealth Management
- Sweden
- Nordic
---
