---
api_specs:
- filename: marsello-account-api-openapi.yml
  format: yaml
  label: Marsello Account API
  slug: marsello-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-account-api-openapi.yml
- filename: marsello-activities-api-openapi.yml
  format: yaml
  label: Marsello Activities API
  slug: marsello-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-activities-api-openapi.yml
- filename: marsello-apps-api-openapi.yml
  format: yaml
  label: Marsello Apps API
  slug: marsello-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-apps-api-openapi.yml
- filename: marsello-checkins-api-openapi.yml
  format: yaml
  label: Marsello Check Ins API
  slug: marsello-checkins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-checkins-api-openapi.yml
- filename: marsello-customerdisplayactivecustomer-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Active Customer API
  slug: marsello-customerdisplayactivecustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplayactivecustomer-api-openapi.yml
- filename: marsello-customerdisplaysettings-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Settings API
  slug: marsello-customerdisplaysettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplaysettings-api-openapi.yml
- filename: marsello-customers-api-openapi.yml
  format: yaml
  label: Marsello Customers API
  slug: marsello-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customers-api-openapi.yml
- filename: marsello-devices-api-openapi.yml
  format: yaml
  label: Marsello Devices API
  slug: marsello-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-devices-api-openapi.yml
- filename: marsello-orderdumps-api-openapi.yml
  format: yaml
  label: Marsello Order Dumps API
  slug: marsello-orderdumps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orderdumps-api-openapi.yml
- filename: marsello-orders-api-openapi.yml
  format: yaml
  label: Marsello Orders API
  slug: marsello-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orders-api-openapi.yml
- filename: marsello-rewards-api-openapi.yml
  format: yaml
  label: Marsello Rewards API
  slug: marsello-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-rewards-api-openapi.yml
- filename: marsello-stores-api-openapi.yml
  format: yaml
  label: Marsello Stores API
  slug: marsello-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-stores-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: marsello.com
  spf: true
hosts:
- cert_expires: Dec 27 22:46:06 2026 GMT
  host: marsello.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Marsello Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marsello, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Marsello
provider_slug: marsello
slug: marsello-domain-security
source_filename: marsello-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marsello.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 22:46:06 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: marsello.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/marsello/security/marsello-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Loyalty
- Marketing
- Retail
- Hospitality
---
