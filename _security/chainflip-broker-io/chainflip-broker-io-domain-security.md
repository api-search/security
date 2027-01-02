---
api_specs:
- filename: chainflip-broker-io-assets-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Assets API
  slug: chainflip-broker-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-assets-api-openapi.yml
- filename: chainflip-broker-io-fees-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Fees API
  slug: chainflip-broker-io-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-fees-api-openapi.yml
- filename: chainflip-broker-io-networks-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Networks API
  slug: chainflip-broker-io-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-networks-api-openapi.yml
- filename: chainflip-broker-io-onboarding-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Onboarding API
  slug: chainflip-broker-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-onboarding-api-openapi.yml
- filename: chainflip-broker-io-quote-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Quote API
  slug: chainflip-broker-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-quote-api-openapi.yml
- filename: chainflip-broker-io-rpc-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Rpc API
  slug: chainflip-broker-io-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-rpc-api-openapi.yml
- filename: chainflip-broker-io-status-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Status API
  slug: chainflip-broker-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-status-api-openapi.yml
- filename: chainflip-broker-io-swap-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Swap API
  slug: chainflip-broker-io-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-swap-api-openapi.yml
- filename: chainflip-broker-io-swaps-api-openapi.yml
  format: yaml
  label: Chainflip Broker as a Service Swaps API
  slug: chainflip-broker-io-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainflip-broker-io/openapi/chainflip-broker-io-swaps-api-openapi.yml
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
  domain: chainflip-broker.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 07:41:12 2027 GMT
  host: chainflip-broker.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 13:58:24 2027 GMT
  host: docs.chainflip-broker.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chainflip Broker as a Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chainflip Broker as a Service, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Chainflip Broker as a Service
provider_slug: chainflip-broker-io
slug: chainflip-broker-io-domain-security
source_filename: chainflip-broker-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chainflip-broker.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:41:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.chainflip-broker.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:58:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chainflip-broker.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chainflip-broker-io/security/chainflip-broker-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- DeFi
- Cryptocurrency
- Brokerage
- Infrastructure
- Company
---
