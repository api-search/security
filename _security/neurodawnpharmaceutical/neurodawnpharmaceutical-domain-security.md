---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: neurodawn.cn
  spf: true
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: www.neurodawn.cn
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neurodawnpharmaceutical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neurodawnpharmaceutical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Neurodawnpharmaceutical
provider_slug: neurodawnpharmaceutical
slug: neurodawnpharmaceutical-domain-security
source_filename: neurodawnpharmaceutical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neurodawn.cn\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: neurodawn.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neurodawnpharmaceutical/security/neurodawnpharmaceutical-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
