---
api_specs:
- filename: volumental-auth-api-openapi.yml
  format: yaml
  label: Volumental Auth API
  slug: volumental-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-auth-api-openapi.yml
- filename: volumental-oauth-api-openapi.yml
  format: yaml
  label: Volumental OAuth API
  slug: volumental-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-oauth-api-openapi.yml
- filename: volumental-recommendations-api-openapi.yml
  format: yaml
  label: Volumental Recommendations API
  slug: volumental-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-recommendations-api-openapi.yml
- filename: volumental-scans-api-openapi.yml
  format: yaml
  label: Volumental Scans API
  slug: volumental-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-scans-api-openapi.yml
- filename: volumental-some-endpoint-api-openapi.yml
  format: yaml
  label: Volumental Some Endpoint API
  slug: volumental-some-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-some-endpoint-api-openapi.yml
- filename: volumental-v1alpha-api-openapi.yml
  format: yaml
  label: Volumental V1Alpha API
  slug: volumental-v1alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-v1alpha-api-openapi.yml
- filename: volumental-v1beta-api-openapi.yml
  format: yaml
  label: Volumental V1Beta API
  slug: volumental-v1beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-v1beta-api-openapi.yml
- filename: volumental-volumental-api-api-openapi.yml
  format: yaml
  label: Volumental Volumental API
  slug: volumental-volumental-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volumental/openapi/volumental-volumental-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: volumental.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 17:53:06 2027 GMT
  host: volumental.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:11:43 2027 GMT
  host: developer.volumental.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 10:34:50 2027 GMT
  host: api.volumental.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Volumental Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volumental, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Volumental
provider_slug: volumental
slug: volumental-domain-security
source_filename: volumental-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volumental.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:53:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.volumental.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:11:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.volumental.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:34:50 2027 GMT\n  hsts: null\ndomains:\n- domain: volumental.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volumental/security/volumental-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retail
- Footwear
- 3D Scanning
- Artificial Intelligence
---
