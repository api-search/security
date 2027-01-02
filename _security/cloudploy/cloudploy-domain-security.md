---
api_specs:
- filename: cloudploy-apps-api-openapi.yml
  format: yaml
  label: CloudPloy Apps API
  slug: cloudploy-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudploy/openapi/cloudploy-apps-api-openapi.yml
- filename: cloudploy-deployments-api-openapi.yml
  format: yaml
  label: CloudPloy Deployments API
  slug: cloudploy-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudploy/openapi/cloudploy-deployments-api-openapi.yml
- filename: cloudploy-rollback-api-openapi.yml
  format: yaml
  label: CloudPloy Rollback API
  slug: cloudploy-rollback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudploy/openapi/cloudploy-rollback-api-openapi.yml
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
  domain: cloudploy.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 09:54:08 2027 GMT
  host: cloudploy.com
  hsts: true
  hsts_max_age: 31536000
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
- host: api.cloudploy.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CloudPloy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudPloy, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CloudPloy
provider_slug: cloudploy
slug: cloudploy-domain-security
source_filename: cloudploy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudploy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:54:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cloudploy.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cloudploy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudploy/security/cloudploy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Deployment
- Artificial Intelligence
- Cloud
- Automation
---
