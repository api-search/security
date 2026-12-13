---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: lianlian.org
  spf: false
hosts:
- cert_expires: Jan 17 10:05:55 2027 GMT
  host: www.lianlian.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LianLian Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LianLian Global, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LianLian Global
provider_slug: lianlian
slug: lianlian-domain-security
source_filename: lianlian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lianlian.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:05:55 2027 GMT\n  hsts: false\ndomains:\n- domain: lianlian.org\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lianlian/security/lianlian-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
