---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: realestatecapitale.ma
    published: true
  dnssec: true
  domain: realestatecapitale.ma
  spf: true
hosts:
- cert_expires: Jan 18 01:20:19 2027 GMT
  host: realestatecapitale.ma
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Real Estate Capitale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Real Estate Capitale, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Real Estate Capitale
provider_slug: realestatecapitale-ma
slug: realestatecapitale-ma-domain-security
source_filename: realestatecapitale-ma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realestatecapitale.ma\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:20:19 2027 GMT\n  hsts: false\ndomains:\n- domain: realestatecapitale.ma\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: realestatecapitale.ma\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/realestatecapitale-ma/security/realestatecapitale-ma-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Real Estate
- Marketplace
- Morocco
- Property Listings
- Data Analytics
---
