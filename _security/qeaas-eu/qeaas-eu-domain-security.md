---
api_specs:
- filename: qeaas-eu-admin-api-openapi.yml
  format: yaml
  label: Q-EaaS Admin API
  slug: qeaas-eu-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-admin-api-openapi.yml
- filename: qeaas-eu-developer-api-openapi.yml
  format: yaml
  label: Q-EaaS Developer API
  slug: qeaas-eu-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-developer-api-openapi.yml
- filename: qeaas-eu-kem-api-openapi.yml
  format: yaml
  label: Q-EaaS Kem API
  slug: qeaas-eu-kem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-kem-api-openapi.yml
- filename: qeaas-eu-public-api-openapi.yml
  format: yaml
  label: Q-EaaS Public API
  slug: qeaas-eu-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-public-api-openapi.yml
- filename: qeaas-eu-verify-api-openapi.yml
  format: yaml
  label: Q-EaaS Verify API
  slug: qeaas-eu-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qeaas-eu/openapi/qeaas-eu-verify-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: qeaas.eu
  spf: true
hosts:
- cert_expires: Feb 20 06:54:08 2027 GMT
  host: qeaas.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Q-EaaS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Q-EaaS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Q-EaaS
provider_slug: qeaas-eu
slug: qeaas-eu-domain-security
source_filename: qeaas-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qeaas.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:54:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qeaas.eu\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qeaas-eu/security/qeaas-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Quantum
- Entropy
- Randomness
- QRNG
- Cryptography
---
