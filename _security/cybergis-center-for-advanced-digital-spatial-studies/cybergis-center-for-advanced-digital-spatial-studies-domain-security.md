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
  domain: illinois.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  6 08:37:13 2027 GMT
  host: cybergis.illinois.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CyberGIS Center for Advanced Digital & Spatial Studies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CyberGIS Center for Advanced Digital & Spatial Studies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CyberGIS Center for Advanced Digital & Spatial Studies
provider_slug: cybergis-center-for-advanced-digital-spatial-studies
slug: cybergis-center-for-advanced-digital-spatial-studies-domain-security
source_filename: cybergis-center-for-advanced-digital-spatial-studies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cybergis.illinois.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:37:13 2027 GMT\n  hsts: null\ndomains:\n- domain: illinois.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cybergis-center-for-advanced-digital-spatial-studies/security/cybergis-center-for-advanced-digital-spatial-studies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geospatial
- HPC
- Open Source
- Research
- Education
---
