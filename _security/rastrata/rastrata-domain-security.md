---
api_specs:
- filename: rastrata-openapi-generated.yml
  format: yaml
  label: Rastrata API
  slug: rastrata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastrata/openapi/_ae-authored/rastrata-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: rastrata.com
  spf: true
hosts:
- cert_expires: Feb 18 01:30:32 2027 GMT
  host: rastrata.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rastrata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rastrata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rastrata
provider_slug: rastrata
slug: rastrata-domain-security
source_filename: rastrata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rastrata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:30:32 2027 GMT\n  hsts: false\ndomains:\n- domain: rastrata.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rastrata/security/rastrata-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Accounting
- Open Source
- Small Business
- Integration
---
