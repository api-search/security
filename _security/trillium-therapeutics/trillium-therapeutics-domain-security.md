---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trilliumtherapeutics.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
hosts:
- host: www.trilliumtherapeutics.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trillium Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trillium Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Trillium Therapeutics
provider_slug: trillium-therapeutics
slug: trillium-therapeutics-domain-security
source_filename: trillium-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trilliumtherapeutics.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: trilliumtherapeutics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trillium-therapeutics/security/trillium-therapeutics-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Life Sciences
- Biopharmaceutical
- Oncology
- Immuno-Oncology
- Cancer Therapeutics
- Acquired
---
