---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: indieflow.me
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.indieflow.me
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IndieFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IndieFlow, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: IndieFlow
provider_slug: indieflow
slug: indieflow-domain-security
source_filename: indieflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indieflow.me\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: indieflow.me\n  dnssec: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indieflow/security/indieflow-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Music
- Music Distribution
- Independent Artists
- Royalties
- Music Management
- Streaming
- Artist Tools
- Techstars
---
