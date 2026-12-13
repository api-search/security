---
api_specs:
- filename: tempguru-co-compliance-api-openapi.yml
  format: yaml
  label: TempGuru Compliance API
  slug: tempguru-co-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-compliance-api-openapi.yml
- filename: tempguru-co-discovery-api-openapi.yml
  format: yaml
  label: TempGuru Discovery API
  slug: tempguru-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-discovery-api-openapi.yml
- filename: tempguru-co-operational-api-openapi.yml
  format: yaml
  label: TempGuru Operational API
  slug: tempguru-co-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-operational-api-openapi.yml
- filename: tempguru-co-planning-api-openapi.yml
  format: yaml
  label: TempGuru Planning API
  slug: tempguru-co-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-planning-api-openapi.yml
- filename: tempguru-co-quote-submission-api-openapi.yml
  format: yaml
  label: TempGuru Quote Submission API
  slug: tempguru-co-quote-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-quote-submission-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tempguru.co
  spf: true
hosts:
- cert_expires: Feb 24 05:20:46 2027 GMT
  host: tempguru.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TempGuru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TempGuru, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TempGuru
provider_slug: tempguru-co
slug: tempguru-co-domain-security
source_filename: tempguru-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tempguru.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 05:20:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tempguru.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempguru-co/security/tempguru-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Staffing
- Event Management
- US
- Canada
- Marketplace
---
