---
api_specs:
- filename: backspin-io-openapi.yml
  format: yaml
  label: Backspin Jobs API
  slug: backspin-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backspin-io/openapi/backspin-io-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: backspin.io
  spf: true
hosts:
- cert_expires: Feb 27 21:37:51 2027 GMT
  host: backspin.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Backspin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Backspin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Backspin
provider_slug: backspin-io
slug: backspin-io-domain-security
source_filename: backspin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: backspin.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:37:51 2027 GMT\n  hsts: false\ndomains:\n- domain: backspin.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backspin-io/security/backspin-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Job
- Job Board
- Recruiting
- Job Postings
- Applicant Tracking Systems
- Human Resources
---
