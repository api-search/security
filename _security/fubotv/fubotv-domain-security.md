---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:infra@fubo.tv"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "google.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fubo.tv
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 22 21:10:24 2027 GMT
  host: www.fubo.tv
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: fuboTV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fuboTV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: fuboTV
provider_slug: fubotv
slug: fubotv-domain-security
source_filename: fubotv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fubo.tv\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 22 21:10:24 2027 GMT\n  hsts: false\ndomains:\n- domain: fubo.tv\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:infra@fubo.tv\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"google.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fubotv/security/fubotv-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Consumer
- Streaming
- Live TV
- Sports
- Media
- Entertainment
- OTT
- Video
---
