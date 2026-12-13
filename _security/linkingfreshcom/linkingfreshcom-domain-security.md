---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: linkingfresh.com
  spf: true
hosts:
- cert_expires: Apr  2 03:46:30 2027 GMT
  host: linkingfresh.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Linking Fresh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linking Fresh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Linking Fresh
provider_slug: linkingfreshcom
slug: linkingfreshcom-domain-security
source_filename: linkingfreshcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linkingfresh.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  2 03:46:30 2027 GMT\n  hsts: false\ndomains:\n- domain: linkingfresh.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkingfreshcom/security/linkingfreshcom-domain-security.yml
summary_line: TLSv1.2
tags:
- Software-as-a-Service
- Digital Trade Platform
---
