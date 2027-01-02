---
api_specs:
- filename: loppee-com-account-api-openapi.yml
  format: yaml
  label: Loppee Account API
  slug: loppee-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-account-api-openapi.yml
- filename: loppee-com-agent-contract-api-openapi.yml
  format: yaml
  label: Loppee Agent Contract API
  slug: loppee-com-agent-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-agent-contract-api-openapi.yml
- filename: loppee-com-business-owner-api-openapi.yml
  format: yaml
  label: Loppee Business Owner API
  slug: loppee-com-business-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-business-owner-api-openapi.yml
- filename: loppee-com-customer-account-api-openapi.yml
  format: yaml
  label: Loppee Customer Account API
  slug: loppee-com-customer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-customer-account-api-openapi.yml
- filename: loppee-com-customer-jobs-api-openapi.yml
  format: yaml
  label: Loppee Customer Jobs API
  slug: loppee-com-customer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-customer-jobs-api-openapi.yml
- filename: loppee-com-destination-address-suggestions-api-openapi.yml
  format: yaml
  label: Loppee Destination Address Suggestions API
  slug: loppee-com-destination-address-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-destination-address-suggestions-api-openapi.yml
- filename: loppee-com-destination-location-proofs-api-openapi.yml
  format: yaml
  label: Loppee Destination Location Proofs API
  slug: loppee-com-destination-location-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-destination-location-proofs-api-openapi.yml
- filename: loppee-com-discovery-api-openapi.yml
  format: yaml
  label: Loppee Discovery API
  slug: loppee-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-discovery-api-openapi.yml
- filename: loppee-com-location-proofs-api-openapi.yml
  format: yaml
  label: Loppee Location Proofs API
  slug: loppee-com-location-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-location-proofs-api-openapi.yml
- filename: loppee-com-moderated-actions-api-openapi.yml
  format: yaml
  label: Loppee Moderated Actions API
  slug: loppee-com-moderated-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-moderated-actions-api-openapi.yml
- filename: loppee-com-operations-api-openapi.yml
  format: yaml
  label: Loppee Operations API
  slug: loppee-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-operations-api-openapi.yml
- filename: loppee-com-trust-cards-api-openapi.yml
  format: yaml
  label: Loppee Trust Cards API
  slug: loppee-com-trust-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loppee-com/openapi/loppee-com-trust-cards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: loppee.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 18:44:21 2027 GMT
  host: loppee.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Loppee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loppee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Loppee
provider_slug: loppee-com
slug: loppee-com-domain-security
source_filename: loppee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loppee.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:44:21 2027 GMT\n  hsts: null\ndomains:\n- domain: loppee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loppee-com/security/loppee-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Business
- Artificial Intelligence
- Marketplace
- Local
- Services
---
