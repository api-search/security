---
api_specs:
- filename: disclosedlabs-com-coas-api-openapi.yml
  format: yaml
  label: Disclosed Labs COAs API
  slug: disclosedlabs-com-coas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-coas-api-openapi.yml
- filename: disclosedlabs-com-labs-api-openapi.yml
  format: yaml
  label: Disclosed Labs Labs API
  slug: disclosedlabs-com-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-labs-api-openapi.yml
- filename: disclosedlabs-com-meta-api-openapi.yml
  format: yaml
  label: Disclosed Labs Meta API
  slug: disclosedlabs-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-meta-api-openapi.yml
- filename: disclosedlabs-com-peptides-api-openapi.yml
  format: yaml
  label: Disclosed Labs Peptides API
  slug: disclosedlabs-com-peptides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-peptides-api-openapi.yml
- filename: disclosedlabs-com-prices-api-openapi.yml
  format: yaml
  label: Disclosed Labs Prices API
  slug: disclosedlabs-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-prices-api-openapi.yml
- filename: disclosedlabs-com-vendors-api-openapi.yml
  format: yaml
  label: Disclosed Labs Vendors API
  slug: disclosedlabs-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-vendors-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: disclosedlabs.com
  spf: true
hosts:
- cert_expires: Jan 22 04:54:23 2027 GMT
  host: www.disclosedlabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Disclosed Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Disclosed Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Disclosed Labs
provider_slug: disclosedlabs-com
slug: disclosedlabs-com-domain-security
source_filename: disclosedlabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.disclosedlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:54:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: disclosedlabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disclosedlabs-com/security/disclosedlabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Healthcare
- FDA
- Peptides
---
