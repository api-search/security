---
description: ''
domains:
- caa:
  - tline.babytree.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: babytree.com
  spf: false
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: babytree.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Babytree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Babytree, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Babytree
provider_slug: babytree
slug: babytree-domain-security
source_filename: babytree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: babytree.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: babytree.com\n  dnssec: true\n  caa:\n  - tline.babytree.com.\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/babytree/security/babytree-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Parenting
- Community
- China
- Baby
- Health
---
