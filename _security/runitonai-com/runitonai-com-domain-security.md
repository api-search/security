---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: runitonai.com
  spf: true
hosts:
- cert_expires: Jan 26 12:40:53 2027 GMT
  host: runitonai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StructLabs.io Pte Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StructLabs.io Pte Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: StructLabs.io Pte Ltd
provider_slug: runitonai-com
slug: runitonai-com-domain-security
source_filename: runitonai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runitonai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:40:53 2027 GMT\n  hsts: false\ndomains:\n- domain: runitonai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runitonai-com/security/runitonai-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Marketing
- Small Business
- Newsletters
---
