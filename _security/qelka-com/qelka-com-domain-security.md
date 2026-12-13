---
api_specs:
- filename: qelka-com-openapi.yml
  format: yaml
  label: Qelka API
  slug: qelka-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qelka-com/openapi/qelka-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: qelka.com
  spf: true
hosts:
- cert_expires: Feb 21 22:45:11 2027 GMT
  host: qelka.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qelka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qelka, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Qelka
provider_slug: qelka-com
slug: qelka-com-domain-security
source_filename: qelka-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qelka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:45:11 2027 GMT\n  hsts: false\ndomains:\n- domain: qelka.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qelka-com/security/qelka-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Phone Validation
- Email Verification
- IP Geolocation
- Data Enrichment
- Fraud Prevention
- Sanctions Screening
- MCP
---
