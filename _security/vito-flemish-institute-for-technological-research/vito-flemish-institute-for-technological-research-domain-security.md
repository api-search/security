---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:snb@vito.be"
  - 0 issuewild "harica.gr"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vito.be
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr 10 08:49:36 2027 GMT
  host: www.vito.be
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
name: VITO (Flemish Institute for Technological Research) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VITO (Flemish Institute for Technological Research), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VITO (Flemish Institute for Technological Research)
provider_slug: vito-flemish-institute-for-technological-research
slug: vito-flemish-institute-for-technological-research-domain-security
source_filename: vito-flemish-institute-for-technological-research-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vito.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 08:49:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vito.be\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:snb@vito.be\"\n  - 0 issuewild \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vito-flemish-institute-for-technological-research/security/vito-flemish-institute-for-technological-research-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Climate
- Water
- Research
- Sustainability
---
