---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: preciosano.cl
  spf: false
hosts:
- cert_expires: Dec 30 21:41:35 2026 GMT
  host: preciosano.cl
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: preciosano-cl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for preciosano-cl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: preciosano-cl
provider_slug: preciosano-cl
slug: preciosano-cl-domain-security
source_filename: preciosano-cl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: preciosano.cl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 21:41:35 2026 GMT\n  hsts: null\ndomains:\n- domain: preciosano.cl\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/preciosano-cl/security/preciosano-cl-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
