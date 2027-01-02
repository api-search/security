---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com; account=97d8cb21ded856f534dc92b1c92f5916fa401221a6e28bf2d05e743d2fdb2455"
  - 0 issue "digicert.com; account=51136c3c2f6cbdb54ec04cce1281652aa6ebf113e2277e32dc2b9e35560e7953"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: questdiagnostics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.questdiagnostics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quest Diagnostics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quest Diagnostics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Quest Diagnostics
provider_slug: quest-diagnostics
slug: quest-diagnostics-domain-security
source_filename: quest-diagnostics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.questdiagnostics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: questdiagnostics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com; account=97d8cb21ded856f534dc92b1c92f5916fa401221a6e28bf2d05e743d2fdb2455\"\n  - 0 issue \"digicert.com; account=51136c3c2f6cbdb54ec04cce1281652aa6ebf113e2277e32dc2b9e35560e7953\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quest-diagnostics/security/quest-diagnostics-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Diagnostics
- Fortune 500
- Healthcare
- Laboratory
- Lab Services
---
