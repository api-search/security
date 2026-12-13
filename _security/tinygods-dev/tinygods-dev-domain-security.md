---
description: ''
domains:
- caa:
  - dlpp50yb.up.railway.app.
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tinygods.dev
  spf: true
hosts:
- cert_expires: Jan 26 14:32:20 2027 GMT
  host: tinygods.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiny Gods Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiny Gods, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Tiny Gods
provider_slug: tinygods-dev
slug: tinygods-dev-domain-security
source_filename: tinygods-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tinygods.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:32:20 2027 GMT\n  hsts: false\ndomains:\n- domain: tinygods.dev\n  dnssec: true\n  caa:\n  - dlpp50yb.up.railway.app.\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tinygods-dev/security/tinygods-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Automation
- Data Tools
- Custom Software
- Integration
---
