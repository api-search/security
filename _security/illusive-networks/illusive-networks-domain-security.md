---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "thawte.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proofpoint.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - github
  - globalsign
  - google
  - microsoft
  - openai
  - webex
  - zoom
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.proofpoint.com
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
name: Illusive Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Illusive Networks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Illusive Networks
provider_slug: illusive-networks
slug: illusive-networks-domain-security
source_filename: illusive-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.proofpoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proofpoint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"thawte.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - github\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - webex\n  - zoom\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/illusive-networks/security/illusive-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Deception Technology
- Identity Threat Detection and Response
- Identity Security
- Lateral Movement Detection
- Acquired
---
