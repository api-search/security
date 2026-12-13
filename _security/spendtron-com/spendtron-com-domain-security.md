---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: spendtron.com
  spf: true
hosts:
- cert_expires: Feb  9 19:08:27 2027 GMT
  host: spendtron.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: spendtron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spendtron, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: spendtron
provider_slug: spendtron-com
slug: spendtron-com-domain-security
source_filename: spendtron-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spendtron.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:08:27 2027 GMT\n  hsts: false\ndomains:\n- domain: spendtron.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spendtron-com/security/spendtron-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- GitHub
- CI
- Cost Optimization
- Open Source
- Browser Tool
---
