---
api_specs:
- filename: openstates-bills-api-openapi.yml
  format: yaml
  label: Open States Bills API
  slug: openstates-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-bills-api-openapi.yml
- filename: openstates-committees-api-openapi.yml
  format: yaml
  label: Open States Committees API
  slug: openstates-committees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-committees-api-openapi.yml
- filename: openstates-events-api-openapi.yml
  format: yaml
  label: Open States Events API
  slug: openstates-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-events-api-openapi.yml
- filename: openstates-jurisdictions-api-openapi.yml
  format: yaml
  label: Open States Jurisdictions API
  slug: openstates-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-jurisdictions-api-openapi.yml
- filename: openstates-metrics-api-openapi.yml
  format: yaml
  label: Open States Metrics API
  slug: openstates-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-metrics-api-openapi.yml
- filename: openstates-people-api-openapi.yml
  format: yaml
  label: Open States People API
  slug: openstates-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstates/openapi/openstates-people-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: pluralpolicy.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openstates.org
  spf: true
hosts:
- cert_expires: Mar  1 08:29:37 2027 GMT
  host: pluralpolicy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 07:03:16 2027 GMT
  host: docs.openstates.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 16:40:03 2027 GMT
  host: openstates.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Open States Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open States, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Open States
provider_slug: openstates
slug: openstates-domain-security
source_filename: openstates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pluralpolicy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:29:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.openstates.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:03:16 2027 GMT\n  hsts: false\n- host: openstates.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:40:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pluralpolicy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: openstates.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openstates/security/openstates-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Government
- Legislative
- Civic Technology
- State Legislature
- Bills
- Legislators
- Committees
- Open Data
- REST
- GraphQL
---
