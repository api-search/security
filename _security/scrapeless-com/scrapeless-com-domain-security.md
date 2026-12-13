---
api_specs:
- filename: scrapeless-com-openapi-generated.yml
  format: yaml
  label: Scrapeless API
  slug: scrapeless-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeless-com/openapi/_ae-authored/scrapeless-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: scrapeless.com
  spf: true
hosts:
- cert_expires: Dec 25 18:38:21 2026 GMT
  host: scrapeless.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrapeless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrapeless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Scrapeless
provider_slug: scrapeless-com
slug: scrapeless-com-domain-security
source_filename: scrapeless-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapeless.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 18:38:21 2026 GMT\n  hsts: false\ndomains:\n- domain: scrapeless.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapeless-com/security/scrapeless-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Web Scraping
- Automation
- Cloud Browser
- Data Infrastructure
---
