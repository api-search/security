---
api_specs:
- filename: halmos-labs-catalogue-api-openapi.yml
  format: yaml
  label: Halmos Labs Catalogue API
  slug: halmos-labs-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-catalogue-api-openapi.yml
- filename: halmos-labs-companies-api-openapi.yml
  format: yaml
  label: Halmos Labs Companies API
  slug: halmos-labs-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-companies-api-openapi.yml
- filename: halmos-labs-facilities-api-openapi.yml
  format: yaml
  label: Halmos Labs Facilities API
  slug: halmos-labs-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-facilities-api-openapi.yml
- filename: halmos-labs-requests-api-openapi.yml
  format: yaml
  label: Halmos Labs Requests API
  slug: halmos-labs-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-requests-api-openapi.yml
- filename: halmos-labs-vocabulary-api-openapi.yml
  format: yaml
  label: Halmos Labs Vocabulary API
  slug: halmos-labs-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-vocabulary-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: halmoslabs.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: physicalvalidation.com
  spf: false
hosts:
- cert_expires: Feb 14 12:30:42 2027 GMT
  host: halmoslabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 01:45:59 2027 GMT
  host: physicalvalidation.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Halmos Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Halmos Labs, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Halmos Labs
provider_slug: halmos-labs
slug: halmos-labs-domain-security
source_filename: halmos-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: halmoslabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: physicalvalidation.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 01:45:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: halmoslabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n- domain: physicalvalidation.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/halmos-labs/security/halmos-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Drug Development
- Life Sciences
- Laboratory Automation
- AI Agents
- Biotechnology
- Scientific Research
- MCP
---
