---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodo.com"
  - 0 issuewild "globalsign.com"
  - 0 iodef "mailto:namecheap@signalsciences.com"
  - 0 issuewild "awstrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signalsciences.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "certainly.com"
  - 0 issue "globalsign.com"
  - 0 iodef "mailto:security@fastly.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fastly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- host: www.signalsciences.com
  https: false
  https_record:
    present: false
- cert_expires: Jan  2 14:58:34 2027 GMT
  host: www.fastly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 23:01:59 2027 GMT
  host: dashboard.signalsciences.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Signal Sciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signal Sciences, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Signal Sciences
provider_slug: signal-sciences
slug: signal-sciences-domain-security
source_filename: signal-sciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.signalsciences.com\n  https_record:\n    present: false\n  https: false\n- host: www.fastly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 14:58:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dashboard.signalsciences.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:01:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signalsciences.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodo.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 iodef \"mailto:namecheap@signalsciences.com\"\n  - 0 issuewild \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fastly.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 iodef \"mailto:security@fastly.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signal-sciences/security/signal-sciences-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Web Application Firewall
- WAF
- API Security
- RASP
- Application Security
- Bot Protection
---
