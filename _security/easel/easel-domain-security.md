---
description: ''
domains:
- bimi: false
  caa:
  - icy-sand-0a3bac010.1.azurestaticapps.net.
  - azurestaticapps1.trafficmanager.net.
  - msha-slice-1-eus2-0.msha-slice-1-eus2-0-ase.p.azurewebsites.net.
  - waws-prod-bn1-d5bb8b62.sip.p.azurewebsites.windows.net.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: easelapps.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: easelapps.ai
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Easel AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Easel AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Easel AI
provider_slug: easel
slug: easel-domain-security
source_filename: easel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: easelapps.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: easelapps.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - icy-sand-0a3bac010.1.azurestaticapps.net.\n  - azurestaticapps1.trafficmanager.net.\n  - msha-slice-1-eus2-0.msha-slice-1-eus2-0-ase.p.azurewebsites.net.\n  - waws-prod-bn1-d5bb8b62.sip.p.azurewebsites.windows.net.\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easel/security/easel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Avatars
- Fashion
- Virtual Try-On
- Advertising
- Computer Vision
- Consumer Applications
---
