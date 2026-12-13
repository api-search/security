---
api_specs:
- filename: photon-agent-discovery-api-openapi.yml
  format: yaml
  label: Photon Agent discovery API
  slug: photon-agent-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-agent-discovery-api-openapi.yml
- filename: photon-newsletter-api-openapi.yml
  format: yaml
  label: Photon Newsletter API
  slug: photon-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-newsletter-api-openapi.yml
- filename: photon-onboarding-api-openapi.yml
  format: yaml
  label: Photon Onboarding API
  slug: photon-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-onboarding-api-openapi.yml
- filename: photon-graph-ql-api-openapi.yml
  format: yaml
  label: Photon Graph QL API
  slug: photon-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photon/openapi/photon-graph-ql-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: photonhealth.com
  spf: false
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: photon.health
  spf: true
hosts:
- cert_expires: Feb 25 16:43:26 2027 GMT
  host: photonhealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 17:17:17 2027 GMT
  host: network.photon.health
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 09:40:36 2027 GMT
  host: ai.photon.health
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Photon Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Photon Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Photon Health
provider_slug: photon
slug: photon-domain-security
source_filename: photon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: photonhealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: network.photon.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 17:17:17 2027 GMT\n  hsts: null\n- host: ai.photon.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: photonhealth.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: photon.health\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/photon/security/photon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- United States
- e-Prescribing
- Pharmacy
- Prescription Routing
- GraphQL
- Clinical API
- Digital Health
- Benefit Check
- OAuth
- Authentication
---
