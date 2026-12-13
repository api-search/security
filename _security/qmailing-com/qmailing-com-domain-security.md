---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qmailing.com
  spf: true
hosts:
- cert_expires: Dec 31 13:05:41 2026 GMT
  host: qmailing.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QMailing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QMailing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QMailing
provider_slug: qmailing-com
slug: qmailing-com-domain-security
source_filename: qmailing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qmailing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 13:05:41 2026 GMT\n  hsts: false\ndomains:\n- domain: qmailing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qmailing-com/security/qmailing-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
