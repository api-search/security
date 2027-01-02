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
  domain: recodetx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - docusign
hosts:
- cert_expires: Mar  9 19:33:32 2027 GMT
  host: recodetx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReCode Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReCode Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReCode Therapeutics
provider_slug: recode-therapeutics
slug: recode-therapeutics-domain-security
source_filename: recode-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recodetx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:33:32 2027 GMT\n  hsts: false\ndomains:\n- domain: recodetx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - docusign\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recode-therapeutics/security/recode-therapeutics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Genetic Medicine
- Biotechnology
- Biopharmaceutical
- mRNA
- Gene Correction
- Lipid Nanoparticles
- Drug Delivery
- Rare Disease
- Cystic Fibrosis
- Primary Ciliary Dyskinesia
- Clinical Trials
- Life Sciences
- Content API
---
