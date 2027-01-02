---
api_specs:
- filename: canada-health-infoway-codesystem-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Code System API
  slug: canada-health-infoway-codesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-codesystem-api-openapi.yml
- filename: canada-health-infoway-conceptmap-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Concept Map API
  slug: canada-health-infoway-conceptmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-conceptmap-api-openapi.yml
- filename: canada-health-infoway-maps-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Maps API
  slug: canada-health-infoway-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-maps-api-openapi.yml
- filename: canada-health-infoway-notification-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Notification API
  slug: canada-health-infoway-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-notification-api-openapi.yml
- filename: canada-health-infoway-packages-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Packages API
  slug: canada-health-infoway-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-packages-api-openapi.yml
- filename: canada-health-infoway-session-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Session API
  slug: canada-health-infoway-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-session-api-openapi.yml
- filename: canada-health-infoway-subsets-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Subsets API
  slug: canada-health-infoway-subsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-subsets-api-openapi.yml
- filename: canada-health-infoway-valueset-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Value Set API
  slug: canada-health-infoway-valueset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-valueset-api-openapi.yml
- filename: canada-health-infoway-capability-statement-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Capability Statement API
  slug: canada-health-infoway-capability-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-capability-statement-api-openapi.yml
- filename: canada-health-infoway-code-systems-api-openapi.yml
  format: yaml
  label: Canada Health Infoway code systems API
  slug: canada-health-infoway-code-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-code-systems-api-openapi.yml
- filename: canada-health-infoway-resource-locations-api-openapi.yml
  format: yaml
  label: Canada Health Infoway Resource Locations API
  slug: canada-health-infoway-resource-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canada-health-infoway/openapi/canada-health-infoway-resource-locations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infoway-inforoute.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 14:06:27 2027 GMT
  host: www.infoway-inforoute.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Feb 24 22:27:55 2027 GMT
  host: termapi.infoway-inforoute.ca
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Canada Health Infoway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Canada Health Infoway, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Canada Health Infoway
provider_slug: canada-health-infoway
slug: canada-health-infoway-domain-security
source_filename: canada-health-infoway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infoway-inforoute.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 14:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: termapi.infoway-inforoute.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 22:27:55 2027 GMT\n  hsts: null\ndomains:\n- domain: infoway-inforoute.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/canada-health-infoway/security/canada-health-infoway-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Healthcare
- Canada
- FHIR
- HL7
- Interoperability
- Terminology
- National Health System
- Digital Health
- Standards
- CA Core
---
