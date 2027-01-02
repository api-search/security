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
  domain: modelbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 00:40:51 2027 GMT
  host: www.modelbit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: doc.modelbit.com
  https: false
  https_record:
    present: false
- host: app.modelbit.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Modelbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modelbit, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Modelbit
provider_slug: modelbit
slug: modelbit-domain-security
source_filename: modelbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.modelbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:40:51 2027 GMT\n  hsts: null\n- host: doc.modelbit.com\n  https_record:\n    present: false\n  https: false\n- host: app.modelbit.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: modelbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modelbit/security/modelbit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- MLOps
- Model Deployment
- Model Inference
- Data Science
- Model Registry
---
