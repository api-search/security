---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: projectstate.online
  spf: true
hosts:
- cert_expires: Feb  7 17:57:18 2027 GMT
  host: projectstate.online
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: projectstate-online Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for projectstate-online, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: projectstate-online
provider_slug: projectstate-online
slug: projectstate-online-domain-security
source_filename: projectstate-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectstate.online\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:57:18 2027 GMT\n  hsts: null\ndomains:\n- domain: projectstate.online\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/projectstate-online/security/projectstate-online-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
