---
api_specs:
- filename: intuned-openapi-generated.yml
  format: yaml
  label: Intuned API
  slug: intuned-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuned/openapi/_ae-authored/intuned-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: intunedhq.com
  spf: true
hosts:
- cert_expires: Feb 26 23:48:40 2027 GMT
  host: intunedhq.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Intuned Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intuned, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Intuned
provider_slug: intuned
slug: intuned-domain-security
source_filename: intuned-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intunedhq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:48:40 2027 GMT\n  hsts: false\ndomains:\n- domain: intunedhq.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intuned/security/intuned-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Integration
- Artificial Intelligence
- Automation
- Web Scraping
---
