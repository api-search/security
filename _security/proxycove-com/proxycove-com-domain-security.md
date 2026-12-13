---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: proxycove.com
  spf: true
hosts:
- cert_expires: Feb 19 13:05:58 2027 GMT
  host: proxycove.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProxyCove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProxyCove, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ProxyCove
provider_slug: proxycove-com
slug: proxycove-com-domain-security
source_filename: proxycove-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxycove.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 13:05:58 2027 GMT\n  hsts: false\ndomains:\n- domain: proxycove.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxycove-com/security/proxycove-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Proxies
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Web Scraping
- Multi‑accounting
---
