---
api_specs:
- filename: sphinxhq-com-cases-api-openapi.yml
  format: yaml
  label: Sphinx Cases API
  slug: sphinxhq-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-cases-api-openapi.yml
- filename: sphinxhq-com-checks-api-openapi.yml
  format: yaml
  label: Sphinx Checks API
  slug: sphinxhq-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-checks-api-openapi.yml
- filename: sphinxhq-com-customers-api-openapi.yml
  format: yaml
  label: Sphinx Customers API
  slug: sphinxhq-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-customers-api-openapi.yml
- filename: sphinxhq-com-documents-api-openapi.yml
  format: yaml
  label: Sphinx Documents API
  slug: sphinxhq-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-documents-api-openapi.yml
- filename: sphinxhq-com-events-api-openapi.yml
  format: yaml
  label: Sphinx Events API
  slug: sphinxhq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-events-api-openapi.yml
- filename: sphinxhq-com-oauth-api-openapi.yml
  format: yaml
  label: Sphinx OAuth API
  slug: sphinxhq-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-oauth-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: sphinxhq.com
  spf: true
hosts:
- cert_expires: Jan 26 03:07:41 2027 GMT
  host: sphinxhq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sphinx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sphinx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sphinx
provider_slug: sphinxhq-com
slug: sphinxhq-com-domain-security
source_filename: sphinxhq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sphinxhq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:07:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sphinxhq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sphinxhq-com/security/sphinxhq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- Financial Crime
- KYC
- KYB
- AI Agents
- Fintech
- Sanctions Screening
- Fraud Prevention
---
