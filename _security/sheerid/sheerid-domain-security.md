---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog"
  - 0 iodef "mailto:ops@sheerid.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sheerid.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Feb  9 04:18:17 2027 GMT
  host: www.sheerid.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SheerID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SheerID, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SheerID
provider_slug: sheerid
slug: sheerid-domain-security
source_filename: sheerid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sheerid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:18:17 2027 GMT\n  hsts: false\ndomains:\n- domain: sheerid.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 iodef \"mailto:ops@sheerid.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sheerid/security/sheerid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity Verification
- Audience Data Platform
- Marketing
- Customer Acquisition
- Customer Loyalty
- Offer Protection
- Audience Network
- Affinity Network
---
