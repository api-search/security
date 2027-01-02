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
  domain: liftaircraft.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Mar  1 19:54:08 2027 GMT
  host: www.liftaircraft.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:04:59 2027 GMT
  host: dev.wix.com
  hsts: true
  hsts_max_age: 120
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LIFT Aircraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LIFT Aircraft, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LIFT Aircraft
provider_slug: lift
slug: lift-domain-security
source_filename: lift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liftaircraft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:54:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: dev.wix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 120\ndomains:\n- domain: liftaircraft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lift/security/lift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Aviation
- eVTOL
- Electric Aircraft
- Urban Air Mobility
- Aerospace
- Transportation
- Experiential Entertainment
- Booking
- MCP
---
