---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: robustintelligence.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa:
  - 128 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  - 128 issuewild "digicert.com"
  - 128 issuewild "identrust.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cisco.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
  - twilio
hosts:
- host: www.robustintelligence.com
  https: false
  https_record:
    present: false
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Robust Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Robust Intelligence, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Robust Intelligence
provider_slug: robust-intelligence
slug: robust-intelligence-domain-security
source_filename: robust-intelligence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.robustintelligence.com\n  https_record:\n    present: false\n  https: false\n- host: www.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\ndomains:\n- domain: robustintelligence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 128 issuewild \"digicert.com\"\n  - 128 issuewild \"identrust.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robust-intelligence/security/robust-intelligence-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Security
- Runtime Protection
- Algorithmic Red Teaming
- LLM Security
- Cisco
- Acquired
- Guardrails
---
