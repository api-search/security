---
api_specs:
- filename: amazon-cloudtrail-event-data-stores-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Event Data Stores API
  slug: amazon-cloudtrail-event-data-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-event-data-stores-api-openapi.yml
- filename: amazon-cloudtrail-events-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Events API
  slug: amazon-cloudtrail-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-events-api-openapi.yml
- filename: amazon-cloudtrail-trails-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Trails API
  slug: amazon-cloudtrail-trails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-trails-api-openapi.yml
- filename: amazon-cloudtrail-channel-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Channel API
  slug: amazon-cloudtrail-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-channel-api-openapi.yml
- filename: amazon-cloudtrail-dashboard-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Dashboard API
  slug: amazon-cloudtrail-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-dashboard-api-openapi.yml
- filename: amazon-cloudtrail-import-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Import API
  slug: amazon-cloudtrail-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-import-api-openapi.yml
- filename: amazon-cloudtrail-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Operations API
  slug: amazon-cloudtrail-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-operations-api-openapi.yml
- filename: amazon-cloudtrail-query-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Query API
  slug: amazon-cloudtrail-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-query-api-openapi.yml
- filename: amazon-cloudtrail-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Resource Policy API
  slug: amazon-cloudtrail-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-resource-policy-api-openapi.yml
- filename: amazon-cloudtrail-tag-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Tag API
  slug: amazon-cloudtrail-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-tag-api-openapi.yml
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
- cert_expires: Oct 21 23:59:59 2026 GMT
  host: cloudtrail.us-east-1.amazonaws.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon CloudTrail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon CloudTrail, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon CloudTrail
provider_slug: amazon-cloudtrail
slug: amazon-cloudtrail-domain-security
source_filename: amazon-cloudtrail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Oct 17 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: cloudtrail.us-east-1.amazonaws.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Oct 21 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n- domain: amazonaws.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudtrail/security/amazon-cloudtrail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Cloud Trail
- Audit
- Compliance
- Governance
- Security
---
