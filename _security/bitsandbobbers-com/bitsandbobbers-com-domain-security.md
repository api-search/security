---
api_specs:
- filename: bitsandbobbers-com-contest-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Contest.json API
  slug: bitsandbobbers-com-contest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-contest-json-api-openapi.yml
- filename: bitsandbobbers-com-model-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Model API
  slug: bitsandbobbers-com-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-model-api-openapi.yml
- filename: bitsandbobbers-com-places-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Places.json API
  slug: bitsandbobbers-com-places-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-places-json-api-openapi.yml
- filename: bitsandbobbers-com-register-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Register API
  slug: bitsandbobbers-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-register-api-openapi.yml
- filename: bitsandbobbers-com-stalls-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Stalls.json API
  slug: bitsandbobbers-com-stalls-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-stalls-json-api-openapi.yml
- filename: bitsandbobbers-com-turn-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Turn API
  slug: bitsandbobbers-com-turn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-turn-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-21'
    index:
    - alpn:
      - h2
      - h3
      target: bitsandbobbers.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: bitsandbobbers.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 20 03:16:59 2027 GMT
  host: bitsandbobbers.com
  hsts: false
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
name: Bits & Bobbers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bits & Bobbers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bits & Bobbers
provider_slug: bitsandbobbers-com
slug: bitsandbobbers-com-domain-security
source_filename: bitsandbobbers-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitsandbobbers.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 03:16:59 2027 GMT\n  hsts: false\ndomains:\n- domain: bitsandbobbers.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: true\n    index:\n    - target: bitsandbobbers.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/bitsandbobbers-com/security/bitsandbobbers-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Gaming
- Simulation
---
