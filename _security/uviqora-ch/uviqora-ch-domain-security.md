---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uviqora.ch
  spf: true
hosts:
- cert_expires: Feb  1 18:25:15 2027 GMT
  host: uviqora.ch
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: uviqora-ch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uviqora-ch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: uviqora-ch
provider_slug: uviqora-ch
slug: uviqora-ch-domain-security
source_filename: uviqora-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uviqora.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:25:15 2027 GMT\n  hsts: null\ndomains:\n- domain: uviqora.ch\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uviqora-ch/security/uviqora-ch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
