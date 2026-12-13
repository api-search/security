---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: sellthenews.org
  spf: true
hosts:
- cert_expires: Jan 26 10:14:41 2027 GMT
  host: sellthenews.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sell The News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sell The News, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Sell The News
provider_slug: sellthenews-org
slug: sellthenews-org-domain-security
source_filename: sellthenews-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sellthenews.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:14:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sellthenews.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellthenews-org/security/sellthenews-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Artificial Intelligence
- Finance
- Market Data
- News
---
