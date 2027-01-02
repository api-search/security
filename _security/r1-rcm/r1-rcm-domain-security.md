---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: r1rcm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: www.r1rcm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.r1rcm.com
  https: false
  https_record:
    present: false
- host: api.r1rcm.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: R1 RCM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for R1 RCM, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: R1 RCM
provider_slug: r1-rcm
slug: r1-rcm-domain-security
source_filename: r1-rcm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.r1rcm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\n- host: developer.r1rcm.com\n  https_record:\n    present: false\n  https: false\n- host: api.r1rcm.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: r1rcm.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/r1-rcm/security/r1-rcm-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Healthcare
- Revenue Cycle
- Technology
---
