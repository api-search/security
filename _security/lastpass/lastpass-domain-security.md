---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:domain@lastpass.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lastpass.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
  - slack
  - twilio
hosts:
- cert_expires: Apr 19 07:46:30 2027 GMT
  host: www.lastpass.com
  hsts: true
  hsts_max_age: 86400000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 14:16:03 2027 GMT
  host: support.lastpass.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 19 07:46:30 2027 GMT
  host: lastpass.com
  hsts: true
  hsts_max_age: 86400000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LastPass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LastPass, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LastPass
provider_slug: lastpass
slug: lastpass-domain-security
source_filename: lastpass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lastpass.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 07:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 86400000\n- host: support.lastpass.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 14:16:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lastpass.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 07:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 86400000\ndomains:\n- domain: lastpass.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:domain@lastpass.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lastpass/security/lastpass-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Password Manager
- Vault
- Identity
- Enterprise
- SSO
- MFA
- Identity Federation
---
