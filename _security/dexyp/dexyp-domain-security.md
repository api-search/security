---
description: ''
domains:
- bimi: false
  caa:
  - 254 issue "amazonaws.com"
  - 255 issue "digicert.com"
  - 255 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thryv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Jan 26 18:00:54 2027 GMT
  host: www.thryv.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dexyp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dexyp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dexyp
provider_slug: dexyp
slug: dexyp-domain-security
source_filename: dexyp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thryv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:00:54 2027 GMT\n  hsts: null\ndomains:\n- domain: thryv.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 254 issue \"amazonaws.com\"\n  - 255 issue \"digicert.com\"\n  - 255 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dexyp/security/dexyp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Business Software
- Software-as-a-Service
- CRM
- Marketing Automation
- Workflow Optimization
---
