---
api_specs:
- filename: amazon-cloudsearch-domains-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Domains API
  slug: amazon-cloudsearch-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-domains-api-openapi.yml
- filename: amazon-cloudsearch-index-fields-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Index Fields API
  slug: amazon-cloudsearch-index-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-index-fields-api-openapi.yml
- filename: amazon-cloudsearch-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Cloudsearch Operations API
  slug: amazon-cloudsearch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-operations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: amazon.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: amazonaws.com
  spf: true
hosts:
- cert_expires: Oct 17 23:59:59 2026 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: cloudsearch.us-east-1.amazonaws.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon CloudSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon CloudSearch, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon CloudSearch
provider_slug: amazon-cloudsearch
slug: amazon-cloudsearch-domain-security
source_filename: amazon-cloudsearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Oct 17 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: cloudsearch.us-east-1.amazonaws.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n- domain: amazonaws.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudsearch/security/amazon-cloudsearch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Cloud Search
- Search
- Full-Text Search
- Managed
---
