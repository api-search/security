---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: flxnetworks.com
  spf: true
hosts:
- cert_expires: Feb 20 01:58:11 2027 GMT
  host: www.flxnetworks.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FLX Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLX Networks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FLX Networks
provider_slug: flx-networks
slug: flx-networks-domain-security
source_filename: flx-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flxnetworks.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 01:58:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flxnetworks.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flx-networks/security/flx-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Engagement
- Manufacturing
- Distribution
- Asset Management
---
