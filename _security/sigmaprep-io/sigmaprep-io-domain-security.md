---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sigmaprep.io
  spf: false
hosts:
- cert_expires: Jan 18 02:38:51 2027 GMT
  host: sigmaprep.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sigma Prep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigma Prep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Sigma Prep
provider_slug: sigmaprep-io
slug: sigmaprep-io-domain-security
source_filename: sigmaprep-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigmaprep.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 02:38:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sigmaprep.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigmaprep-io/security/sigmaprep-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- SAT
- Test Prep
- E-Learning
- Company
---
