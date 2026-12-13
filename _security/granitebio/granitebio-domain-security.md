---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: granitebio.com
  spf: true
hosts:
- cert_expires: Feb 19 21:05:47 2027 GMT
  host: www.granitebio.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Granite Bio AG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Granite Bio AG, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Granite Bio AG
provider_slug: granitebio
slug: granitebio-domain-security
source_filename: granitebio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.granitebio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 21:05:47 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: granitebio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/granitebio/security/granitebio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Biotechnology
- Therapeutic Antibodies
- Inflammatory Disease
- Autoimmune Disease
- Fibrosis
---
