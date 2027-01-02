---
description: ''
domains:
- bimi: false
  caa:
  - cdn-yz-sd.72dns.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ximmerse.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.ximmerse.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ximmerse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ximmerse, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ximmerse
provider_slug: ximmerse
slug: ximmerse-domain-security
source_filename: ximmerse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ximmerse.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ximmerse.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - cdn-yz-sd.72dns.net.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ximmerse/security/ximmerse-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Mixed Reality
- Augmented Reality
- Virtual Reality
- XR Headsets
- Spatial Computing
- Simulation Training
- Hardware
- China
---
