---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secondspectrum.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geniussports.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.secondspectrum.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: performancestudio.geniussports.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan  5 23:59:59 2027 GMT
  host: geniussports.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Second Spectrum (Genius Sports) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Second Spectrum (Genius Sports), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Second Spectrum (Genius Sports)
provider_slug: second-spectrum
slug: second-spectrum-domain-security
source_filename: second-spectrum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.secondspectrum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: null\n- host: performancestudio.geniussports.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\n- host: geniussports.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: secondspectrum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - apple\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: geniussports.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/second-spectrum/security/second-spectrum-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Sports Tracking
- Computer Vision
- Artificial Intelligence
- Broadcast
- NBA
- Premier League
- Genius Sports
- Performance Studio
- Skeletal Tracking
- Optical Tracking
- Augmented Broadcast
---
