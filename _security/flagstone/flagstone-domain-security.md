---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: flagstone.tech
  spf: true
hosts:
- cert_expires: Feb 24 08:32:38 2027 GMT
  host: flagstone.tech
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flagstone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flagstone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Flagstone
provider_slug: flagstone
slug: flagstone-domain-security
source_filename: flagstone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flagstone.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:32:38 2027 GMT\n  hsts: false\ndomains:\n- domain: flagstone.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flagstone/security/flagstone-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Industrial
- Software
- Manufacturing
---
