---
api_specs:
- filename: inite-solutions-contact-api-openapi.yml
  format: yaml
  label: INITE SOLUTIONS Contact API
  slug: inite-solutions-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inite-solutions/openapi/inite-solutions-contact-api-openapi.yml
- filename: inite-solutions-resources-api-openapi.yml
  format: yaml
  label: INITE SOLUTIONS Resources API
  slug: inite-solutions-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inite-solutions/openapi/inite-solutions-resources-api-openapi.yml
- filename: inite-solutions-robots-txt-api-openapi.yml
  format: yaml
  label: INITE SOLUTIONS Robots.txt API
  slug: inite-solutions-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inite-solutions/openapi/inite-solutions-robots-txt-api-openapi.yml
- filename: inite-solutions-sitemap-xml-api-openapi.yml
  format: yaml
  label: INITE SOLUTIONS Sitemap.xml API
  slug: inite-solutions-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inite-solutions/openapi/inite-solutions-sitemap-xml-api-openapi.yml
- filename: inite-solutions-voice-search-api-openapi.yml
  format: yaml
  label: INITE SOLUTIONS Voice Search API
  slug: inite-solutions-voice-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inite-solutions/openapi/inite-solutions-voice-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inite.solutions
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 01:13:08 2027 GMT
  host: inite.solutions
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: INITE SOLUTIONS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for INITE SOLUTIONS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: INITE SOLUTIONS
provider_slug: inite-solutions
slug: inite-solutions-domain-security
source_filename: inite-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inite.solutions\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:13:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inite.solutions\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inite-solutions/security/inite-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Engagement
- Voice AI
- Sales AI
- Social AI
---
