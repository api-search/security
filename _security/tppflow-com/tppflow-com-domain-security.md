---
api_specs:
- filename: tppflow-com-cbp-api-openapi.yml
  format: yaml
  label: tppflow-com Cbp API
  slug: tppflow-com-cbp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-cbp-api-openapi.yml
- filename: tppflow-com-faa-api-openapi.yml
  format: yaml
  label: tppflow-com Faa API
  slug: tppflow-com-faa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-faa-api-openapi.yml
- filename: tppflow-com-fcc-api-openapi.yml
  format: yaml
  label: tppflow-com Fcc API
  slug: tppflow-com-fcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-fcc-api-openapi.yml
- filename: tppflow-com-fda-api-openapi.yml
  format: yaml
  label: tppflow-com Fda API
  slug: tppflow-com-fda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-fda-api-openapi.yml
- filename: tppflow-com-meta-api-openapi.yml
  format: yaml
  label: tppflow-com Meta API
  slug: tppflow-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-meta-api-openapi.yml
- filename: tppflow-com-nppes-api-openapi.yml
  format: yaml
  label: tppflow-com Nppes API
  slug: tppflow-com-nppes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-nppes-api-openapi.yml
- filename: tppflow-com-rrc-api-openapi.yml
  format: yaml
  label: tppflow-com Rrc API
  slug: tppflow-com-rrc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-rrc-api-openapi.yml
- filename: tppflow-com-toll-api-openapi.yml
  format: yaml
  label: tppflow-com Toll API
  slug: tppflow-com-toll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-toll-api-openapi.yml
- filename: tppflow-com-usda-api-openapi.yml
  format: yaml
  label: tppflow-com Usda API
  slug: tppflow-com-usda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-usda-api-openapi.yml
- filename: tppflow-com-warn-api-openapi.yml
  format: yaml
  label: tppflow-com Warn API
  slug: tppflow-com-warn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tppflow-com/openapi/tppflow-com-warn-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tppflow.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 22:17:16 2027 GMT
  host: tppflow.com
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
- cert_expires: Feb 13 22:17:16 2027 GMT
  host: api.tppflow.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tppflow-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tppflow-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: tppflow-com
provider_slug: tppflow-com
slug: tppflow-com-domain-security
source_filename: tppflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tppflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:17:16 2027 GMT\n  hsts: null\n- host: api.tppflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:17:16 2027 GMT\n  hsts: null\ndomains:\n- domain: tppflow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tppflow-com/security/tppflow-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Analytics
---
