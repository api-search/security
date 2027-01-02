---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: servicenow.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: May 22 23:59:59 2027 GMT
  host: www.servicenow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Element AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Element AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Element AI
provider_slug: element-ai
slug: element-ai-domain-security
source_filename: element-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.servicenow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: servicenow.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - twilio\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/element-ai/security/element-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Natural Language Processing
- Computer Vision
- Enterprise AI
- Montreal
- Acquired
- ServiceNow
---
