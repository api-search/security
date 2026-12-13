---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: leroymerlin.fr
  spf: true
hosts:
- cert_expires: Mar 20 10:03:34 2027 GMT
  host: leroymerlin.fr
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Leroy Merlin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leroy Merlin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Leroy Merlin
provider_slug: leroy-merlin
slug: leroy-merlin-domain-security
source_filename: leroy-merlin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leroymerlin.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 10:03:34 2027 GMT\n  hsts: null\ndomains:\n- domain: leroymerlin.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leroy-merlin/security/leroy-merlin-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
