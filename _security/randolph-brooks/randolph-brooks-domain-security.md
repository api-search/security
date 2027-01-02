---
description: ''
domains:
- bimi: true
  caa:
  - 1 issue "letsencrypt.org"
  - 1 issuewild "digicert.com"
  - 1 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rbfcu.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - facebook
  - microsoft
  - miro
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: www.rbfcu.org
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
name: Randolph-Brooks FCU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Randolph-Brooks FCU, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Randolph-Brooks FCU
provider_slug: randolph-brooks
slug: randolph-brooks-domain-security
source_filename: randolph-brooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rbfcu.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rbfcu.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 1 issue \"letsencrypt.org\"\n  - 1 issuewild \"digicert.com\"\n  - 1 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - facebook\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/randolph-brooks/security/randolph-brooks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Banking
- United States
- Credit Union
- Consumer Banking
- Open Finance
---
