---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: yellowstake.com
  spf: true
hosts:
- cert_expires: Feb 25 18:10:49 2027 GMT
  host: yellowstake.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yellow Stake (Agent Desk) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yellow Stake (Agent Desk), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yellow Stake (Agent Desk)
provider_slug: yellowstake-com
slug: yellowstake-com-domain-security
source_filename: yellowstake-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yellowstake.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:10:49 2027 GMT\n  hsts: false\ndomains:\n- domain: yellowstake.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yellowstake-com/security/yellowstake-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Leads
- Auto
- Agency
- B2B
---
