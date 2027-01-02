---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:eng@csm.ai"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: csm.ai
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.csm.ai
  https: false
  https_record:
    present: false
- host: docs.csm.ai
  https: false
  https_record:
    present: false
- host: api.csm.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Common Sense Machines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Common Sense Machines, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Common Sense Machines
provider_slug: csm
slug: csm-domain-security
source_filename: csm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.csm.ai\n  https_record:\n    present: false\n  https: false\n- host: docs.csm.ai\n  https_record:\n    present: false\n  https: false\n- host: api.csm.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: csm.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:eng@csm.ai\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/csm/security/csm-domain-security.yml
summary_line: DMARC
tags:
- Artificial Intelligence
- 3D
- World Models
- Scene Generation
- Generative
- Robotics
---
