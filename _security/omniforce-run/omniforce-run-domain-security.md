---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "0"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: omniforce.run
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.omniforce.run
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OmniForce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OmniForce, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OmniForce
provider_slug: omniforce-run
slug: omniforce-run-domain-security
source_filename: omniforce-run-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.omniforce.run\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: omniforce.run\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"0\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omniforce-run/security/omniforce-run-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Artificial Intelligence
- SEO
- Marketing
- Software-as-a-Service
- Generative AI
---
