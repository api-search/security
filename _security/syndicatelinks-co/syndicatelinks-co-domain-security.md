---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: syndicatelinks.co
  spf: true
hosts:
- cert_expires: Feb  8 00:49:29 2027 GMT
  host: syndicatelinks.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Syndicate Links Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syndicate Links, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Syndicate Links
provider_slug: syndicatelinks-co
slug: syndicatelinks-co-domain-security
source_filename: syndicatelinks-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: syndicatelinks.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:49:29 2027 GMT\n  hsts: false\ndomains:\n- domain: syndicatelinks.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syndicatelinks-co/security/syndicatelinks-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Affiliates
- Payments
- Agent Economy
- Commerce
---
