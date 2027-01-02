---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "GoDaddy.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yousician.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: yousician.com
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
name: Yousician Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yousician, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yousician
provider_slug: yousician
slug: yousician-domain-security
source_filename: yousician-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yousician.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yousician.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"GoDaddy.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yousician/security/yousician-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Education
- Learning
- Gaming
- Platform
- Company
---
