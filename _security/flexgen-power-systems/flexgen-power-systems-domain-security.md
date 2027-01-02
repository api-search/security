---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flexgen.com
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
  - miro
  - openai
hosts:
- cert_expires: Feb  3 13:37:38 2027 GMT
  host: www.flexgen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FlexGen Power Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlexGen Power Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FlexGen Power Systems
provider_slug: flexgen-power-systems
slug: flexgen-power-systems-domain-security
source_filename: flexgen-power-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flexgen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:37:38 2027 GMT\n  hsts: null\ndomains:\n- domain: flexgen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexgen-power-systems/security/flexgen-power-systems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Energy Storage
- Battery Energy Storage
- Energy Management
- Grid
- Utilities
- Renewable Energy
- Industrial IoT
- SCADA
---
