---
api_specs:
- filename: shadeform-instance-types-api-openapi.yml
  format: yaml
  label: Shadeform Instance Types API
  slug: shadeform-instance-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadeform/openapi/shadeform-instance-types-api-openapi.yml
- filename: shadeform-instances-api-openapi.yml
  format: yaml
  label: Shadeform Instances API
  slug: shadeform-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadeform/openapi/shadeform-instances-api-openapi.yml
- filename: shadeform-ssh-keys-api-openapi.yml
  format: yaml
  label: Shadeform SSH Keys API
  slug: shadeform-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadeform/openapi/shadeform-ssh-keys-api-openapi.yml
- filename: shadeform-templates-api-openapi.yml
  format: yaml
  label: Shadeform Templates API
  slug: shadeform-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadeform/openapi/shadeform-templates-api-openapi.yml
- filename: shadeform-volumes-api-openapi.yml
  format: yaml
  label: Shadeform Volumes API
  slug: shadeform-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shadeform/openapi/shadeform-volumes-api-openapi.yml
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
  domain: shadeform.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 19:25:16 2027 GMT
  host: www.shadeform.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 18 19:25:15 2027 GMT
  host: docs.shadeform.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 24 09:23:06 2027 GMT
  host: api.shadeform.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shadeform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shadeform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shadeform
provider_slug: shadeform
slug: shadeform-domain-security
source_filename: shadeform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shadeform.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:25:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.shadeform.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:25:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shadeform.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:23:06 2027 GMT\n  hsts: null\ndomains:\n- domain: shadeform.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shadeform/security/shadeform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GPU
- Cloud
- Marketplace
- Compute
- Infrastructure
- Artificial Intelligence
---
