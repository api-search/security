---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:security@sgnl.ai"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sgnl.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@sgnl.ai"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sgnlapis.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 14:29:56 2027 GMT
  host: sgnl.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 14:30:07 2027 GMT
  host: developer.sgnl.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: clientname.sgnlapis.cloud
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SGNL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SGNL, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SGNL
provider_slug: sgnl
slug: sgnl-domain-security
source_filename: sgnl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sgnl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.sgnl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:30:07 2027 GMT\n  hsts: false\n- host: clientname.sgnlapis.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sgnl.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:security@sgnl.ai\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: sgnlapis.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@sgnl.ai\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sgnl/security/sgnl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Identity
- Authorization
- Identity and Access Management
- CAEP
- Shared Signals
- Zero Standing Privilege
---
