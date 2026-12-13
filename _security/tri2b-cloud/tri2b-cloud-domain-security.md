---
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-27'
    index:
    - alpn:
      - h2
      - h3
      target: tri2b.cloud
    published: true
  dnssec: true
  domain: tri2b.cloud
  spf: true
hosts:
- cert_expires: Jan 21 10:20:26 2027 GMT
  host: tri2b.cloud
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tri2b Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tri2b, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Tri2b
provider_slug: tri2b-cloud
slug: tri2b-cloud-domain-security
source_filename: tri2b-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tri2b.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:20:26 2027 GMT\n  hsts: false\ndomains:\n- domain: tri2b.cloud\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: true\n    index:\n    - target: tri2b.cloud\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/tri2b-cloud/security/tri2b-cloud-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Software
- Web Development
- Laravel
- Kubernetes
---
