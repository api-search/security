---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: openap.ai
  spf: true
hosts:
- cert_expires: Feb  7 08:26:34 2027 GMT
  host: www.openap.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenAP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenAP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenAP
provider_slug: openap
slug: openap-domain-security
source_filename: openap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openap.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:26:34 2027 GMT\n  hsts: false\ndomains:\n- domain: openap.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openap/security/openap-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Automation
- Artificial Intelligence
- PeopleSoft
- Invoicing
- Company
---
