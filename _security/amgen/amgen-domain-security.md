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
  dnssec: false
  dnssec_validated: false
  domain: amgen.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jun 29 23:59:59 2027 GMT
  host: www.amgen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amgen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amgen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Amgen
provider_slug: amgen
slug: amgen-domain-security
source_filename: amgen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.amgen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amgen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amgen/security/amgen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Biotechnology
- Biopharmaceutical
- Oncology
- Inflammation
- Cardiovascular
- Rare Disease
- Biosimilars
- Life Sciences
- Fortune 500
---
