---
api_specs:
- filename: privatesuperintelligence-si-assessment-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Assessment API
  slug: privatesuperintelligence-si-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-assessment-api-openapi.yml
- filename: privatesuperintelligence-si-public-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Public API
  slug: privatesuperintelligence-si-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-public-api-openapi.yml
- filename: privatesuperintelligence-si-registration-api-openapi.yml
  format: yaml
  label: Private SuperIntelligence Registration API
  slug: privatesuperintelligence-si-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privatesuperintelligence-si/openapi/privatesuperintelligence-si-registration-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: privatesuperintelligence.si
  spf: true
hosts:
- cert_expires: Jan  4 22:10:18 2027 GMT
  host: privatesuperintelligence.si
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Private SuperIntelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Private SuperIntelligence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Private SuperIntelligence
provider_slug: privatesuperintelligence-si
slug: privatesuperintelligence-si-domain-security
source_filename: privatesuperintelligence-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: privatesuperintelligence.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 22:10:18 2027 GMT\n  hsts: false\ndomains:\n- domain: privatesuperintelligence.si\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/privatesuperintelligence-si/security/privatesuperintelligence-si-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Private
- Enterprise
- Security
---
