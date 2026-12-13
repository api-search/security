---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: taddy.org
  spf: true
hosts:
- cert_expires: Feb  8 21:52:58 2027 GMT
  host: taddy.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:47:41 2027 GMT
  host: api.taddy.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taddy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taddy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Taddy
provider_slug: taddy
slug: taddy-domain-security
source_filename: taddy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taddy.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:52:58 2027 GMT\n  hsts: false\n- host: api.taddy.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:47:41 2027 GMT\n  hsts: false\ndomains:\n- domain: taddy.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taddy/security/taddy-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Podcasts
- Comics
- GraphQL
- Search
- Transcripts
- Media
- Content
- Audio
- Webhook
- Episodes
---
