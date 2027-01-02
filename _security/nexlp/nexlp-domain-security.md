---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@revealdata.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nexlp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: nexlp.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NexLP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NexLP, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NexLP
provider_slug: nexlp
slug: nexlp-domain-security
source_filename: nexlp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexlp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nexlp.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@revealdata.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexlp/security/nexlp-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Legal
- Legal Tech
- Artificial Intelligence
- eDiscovery
- Compliance
- Investigations
- Acquired
---
