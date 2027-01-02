---
api_specs:
- filename: outscale-clusters-api-openapi.yml
  format: yaml
  label: 3DS OUTSCALE Clusters API
  slug: outscale-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outscale/openapi/outscale-clusters-api-openapi.yml
- filename: outscale-myip-api-openapi.yml
  format: yaml
  label: 3DS OUTSCALE My Ip API
  slug: outscale-myip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outscale/openapi/outscale-myip-api-openapi.yml
- filename: outscale-projects-api-openapi.yml
  format: yaml
  label: 3DS OUTSCALE Projects API
  slug: outscale-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outscale/openapi/outscale-projects-api-openapi.yml
- filename: outscale-quotas-api-openapi.yml
  format: yaml
  label: 3DS OUTSCALE Quotas API
  slug: outscale-quotas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outscale/openapi/outscale-quotas-api-openapi.yml
- filename: outscale-templates-api-openapi.yml
  format: yaml
  label: 3DS OUTSCALE Templates API
  slug: outscale-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outscale/openapi/outscale-templates-api-openapi.yml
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
  domain: outscale.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Mar  1 02:03:25 2027 GMT
  host: outscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  1 02:04:01 2027 GMT
  host: docs.outscale.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 3DS OUTSCALE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 3DS OUTSCALE, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 3DS OUTSCALE
provider_slug: outscale
slug: outscale-domain-security
source_filename: outscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: outscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 02:03:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.outscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 02:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: outscale.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outscale/security/outscale-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Cloud
- Infrastructure-as-a-Service
- Compute
- Storage
- Networking
---
