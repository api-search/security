---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: camlist.com
  spf: true
hosts:
- cert_expires: Feb  4 04:44:54 2027 GMT
  host: www.camlist.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Camlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Camlist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Camlist
provider_slug: camlist
slug: camlist-domain-security
source_filename: camlist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.camlist.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 04:44:54 2027 GMT\n  hsts: null\ndomains:\n- domain: camlist.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/camlist/security/camlist-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
