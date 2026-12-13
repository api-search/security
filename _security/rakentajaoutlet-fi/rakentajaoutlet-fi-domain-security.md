---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: rakentajaoutlet.fi
  spf: true
hosts:
- cert_expires: Dec 26 07:46:24 2026 GMT
  host: rakentajaoutlet.fi
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rakentaja Outlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rakentaja Outlet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rakentaja Outlet
provider_slug: rakentajaoutlet-fi
slug: rakentajaoutlet-fi-domain-security
source_filename: rakentajaoutlet-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rakentajaoutlet.fi\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 07:46:24 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rakentajaoutlet.fi\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rakentajaoutlet-fi/security/rakentajaoutlet-fi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retail
- Electrical
- HVAC
- Finland
---
