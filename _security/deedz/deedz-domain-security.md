---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: deedz.fr
  spf: true
hosts:
- cert_expires: Dec 30 14:47:32 2026 GMT
  host: www.deedz.fr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Deedz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deedz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Deedz
provider_slug: deedz
slug: deedz-domain-security
source_filename: deedz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deedz.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 14:47:32 2026 GMT\n  hsts: false\ndomains:\n- domain: deedz.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deedz/security/deedz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
