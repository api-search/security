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
  domain: polygraph.so
  spf: true
hosts:
- cert_expires: Feb 19 09:02:39 2027 GMT
  host: polygraph.so
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: polygraph-so Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for polygraph-so, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: polygraph-so
provider_slug: polygraph-so
slug: polygraph-so-domain-security
source_filename: polygraph-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polygraph.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:02:39 2027 GMT\n  hsts: null\ndomains:\n- domain: polygraph.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polygraph-so/security/polygraph-so-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Analytics
- Visualization
- Dashboards
- Reporting
- Enterprise
---
