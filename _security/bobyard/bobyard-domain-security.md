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
  domain: bobyard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 24 22:43:03 2027 GMT
  host: bobyard.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: peaceful-cherimoya-wdlsjqcuk59kr0mjwxuzjpqg.herokudns.com.
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bobyard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bobyard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bobyard
provider_slug: bobyard
slug: bobyard-domain-security
source_filename: bobyard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bobyard.com\n  https_record:\n    present: true\n    priority: 1\n    target: peaceful-cherimoya-wdlsjqcuk59kr0mjwxuzjpqg.herokudns.com.\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:43:03 2027 GMT\n  hsts: null\ndomains:\n- domain: bobyard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bobyard/security/bobyard-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Construction
- Construction Technology
- Estimating
- Takeoff
- Artificial Intelligence
- Contractors
- Preconstruction
---
