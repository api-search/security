---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: verdivabio.com
  spf: true
hosts:
- cert_expires: Feb  5 14:32:42 2027 GMT
  host: verdivabio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verdiva Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verdiva Bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verdiva Bio
provider_slug: verdivabio
slug: verdivabio-domain-security
source_filename: verdivabio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verdivabio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:32:42 2027 GMT\n  hsts: false\ndomains:\n- domain: verdivabio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verdivabio/security/verdivabio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Biopharma
- Obesity
- Cardiometabolic
- Therapeutics
- Healthcare
---
