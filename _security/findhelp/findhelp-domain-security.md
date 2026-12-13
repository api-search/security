---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: findhelp.org
  spf: true
hosts:
- cert_expires: Jan  2 15:15:43 2027 GMT
  host: www.findhelp.org
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Findhelp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Findhelp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Findhelp
provider_slug: findhelp
slug: findhelp-domain-security
source_filename: findhelp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.findhelp.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 15:15:43 2027 GMT\n  hsts: null\ndomains:\n- domain: findhelp.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findhelp/security/findhelp-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Social Care
- Health
- Community
- Platform
---
