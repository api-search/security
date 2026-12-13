---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: haimacloud.com
  spf: true
hosts:
- cert_expires: Jan  3 02:12:49 2027 GMT
  host: www.haimacloud.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Haimacloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Haimacloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Haimacloud
provider_slug: haimacloud
slug: haimacloud-domain-security
source_filename: haimacloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.haimacloud.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  3 02:12:49 2027 GMT\n  hsts: false\ndomains:\n- domain: haimacloud.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/haimacloud/security/haimacloud-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
---
