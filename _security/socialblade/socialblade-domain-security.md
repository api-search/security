---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: socialblade.com
  spf: true
hosts:
- cert_expires: Feb 21 17:19:12 2027 GMT
  host: socialblade.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Social Blade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Social Blade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Social Blade
provider_slug: socialblade
slug: socialblade-domain-security
source_filename: socialblade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialblade.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:19:12 2027 GMT\n  hsts: false\ndomains:\n- domain: socialblade.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialblade/security/socialblade-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Analytics
- Social Media
- Influencer Data
- Creator Statistics
- Business-API
---
