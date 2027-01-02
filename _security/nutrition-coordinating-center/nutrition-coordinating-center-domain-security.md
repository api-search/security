---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: umn.edu
  mta_sts: true
  mx: 10
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jun  1 18:00:15 2027 GMT
  host: www.ncc.umn.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nutrition Coordinating Center (University of Minnesota) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nutrition Coordinating Center (University of Minnesota), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nutrition Coordinating Center (University of Minnesota)
provider_slug: nutrition-coordinating-center
slug: nutrition-coordinating-center-domain-security
source_filename: nutrition-coordinating-center-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ncc.umn.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 18:00:15 2027 GMT\n  hsts: false\ndomains:\n- domain: umn.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  mx: 10\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nutrition-coordinating-center/security/nutrition-coordinating-center-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Nutrition
- Dietary Assessment
- Food Composition
- Research
- University
---
