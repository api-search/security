---
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: wiv.ai
  spf: true
hosts:
- cert_expires: Jan 30 12:33:02 2027 GMT
  host: wiv.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wiv, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wiv
provider_slug: wiv-ai
slug: wiv-ai-domain-security
source_filename: wiv-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiv.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:33:02 2027 GMT\n  hsts: false\ndomains:\n- domain: wiv.ai\n  dnssec: true\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiv-ai/security/wiv-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- FinOps
- Cloud Cost
- Artificial Intelligence
- Automation
- Software-as-a-Service
---
