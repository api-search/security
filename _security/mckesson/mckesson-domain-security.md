---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "identrust.com"
  - 0 issuemail "identrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuemail "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mckesson.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - postman
  - salesforce
  - twilio
hosts:
- cert_expires: Mar  6 15:20:56 2027 GMT
  host: www.mckesson.com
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
name: McKesson Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for McKesson, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: McKesson
provider_slug: mckesson
slug: mckesson-domain-security
source_filename: mckesson-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mckesson.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:20:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mckesson.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"identrust.com\"\n  - 0 issuemail \"identrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuemail \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  - postman\n  - salesforce\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mckesson/security/mckesson-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Distribution
- Fortune 500
- Healthcare
- Medical Supplies
- Pharmaceuticals
---
