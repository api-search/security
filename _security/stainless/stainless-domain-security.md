---
api_specs:
- filename: stainless-build-target-outputs-api-openapi.yml
  format: yaml
  label: Stainless Build Target Outputs API
  slug: stainless-build-target-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-build-target-outputs-api-openapi.yml
- filename: stainless-builds-api-openapi.yml
  format: yaml
  label: Stainless Builds API
  slug: stainless-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-builds-api-openapi.yml
- filename: stainless-orgs-api-openapi.yml
  format: yaml
  label: Stainless Orgs API
  slug: stainless-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-orgs-api-openapi.yml
- filename: stainless-projects-api-openapi.yml
  format: yaml
  label: Stainless Projects API
  slug: stainless-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-projects-api-openapi.yml
- filename: stainless-user-api-openapi.yml
  format: yaml
  label: Stainless User API
  slug: stainless-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-user-api-openapi.yml
- filename: stainless-spec-api-openapi.yml
  format: yaml
  label: Stainless Spec API
  slug: stainless-spec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-spec-api-openapi.yml
- filename: stainless-open-api-api-openapi.yml
  format: yaml
  label: Stainless Open API
  slug: stainless-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stainless/openapi/stainless-open-api-api-openapi.yml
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
  domain: stainless.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 21:06:17 2027 GMT
  host: www.stainless.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stainless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stainless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stainless
provider_slug: stainless
slug: stainless-domain-security
source_filename: stainless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stainless.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:06:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stainless.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stainless/security/stainless-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Generation
- Documentation
- Developer Experience
- MCP
- Platform
- SDK
- Terraform
- SDK Generation
- OpenAPI
---
