---
api_specs:
- filename: agrio-balance-api-openapi.yml
  format: yaml
  label: agrio Balance API
  slug: agrio-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agrio/openapi/agrio-balance-api-openapi.yml
- filename: agrio-crops-api-openapi.yml
  format: yaml
  label: agrio Crops API
  slug: agrio-crops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agrio/openapi/agrio-crops-api-openapi.yml
- filename: agrio-diagnose-api-openapi.yml
  format: yaml
  label: agrio Diagnose API
  slug: agrio-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agrio/openapi/agrio-diagnose-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: agrio.app
  spf: false
- caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: gateway.dev
  spf: true
hosts:
- cert_expires: Apr 20 13:57:33 2027 GMT
  host: agrio.app
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Jan 28 16:25:06 2027 GMT
  host: pro.agrio.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 08:26:31 2027 GMT
  host: agrio-api-gateway-6it0wqn1.uc.gateway.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agrio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agrio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Agrio
provider_slug: agrio
slug: agrio-domain-security
source_filename: agrio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agrio.app\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 20 13:57:33 2027 GMT\n  hsts: false\n- host: pro.agrio.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:25:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: agrio-api-gateway-6it0wqn1.uc.gateway.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:26:31 2027 GMT\n  hsts: null\ndomains:\n- domain: agrio.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: gateway.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agrio/security/agrio-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Agriculture
- Plant Disease
- Pest Detection
- Artificial Intelligence
- Crop Advisory
---
