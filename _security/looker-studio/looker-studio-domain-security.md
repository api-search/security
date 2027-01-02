---
api_specs:
- filename: looker-studio-assets-api-openapi.yml
  format: yaml
  label: Looker Studio Assets API
  slug: looker-studio-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-assets-api-openapi.yml
- filename: looker-studio-authentication-api-openapi.yml
  format: yaml
  label: Looker Studio Authentication API
  slug: looker-studio-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-authentication-api-openapi.yml
- filename: looker-studio-configuration-api-openapi.yml
  format: yaml
  label: Looker Studio Configuration API
  slug: looker-studio-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-configuration-api-openapi.yml
- filename: looker-studio-data-api-openapi.yml
  format: yaml
  label: Looker Studio Data API
  slug: looker-studio-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-data-api-openapi.yml
- filename: looker-studio-embed-api-openapi.yml
  format: yaml
  label: Looker Studio Embed API
  slug: looker-studio-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-embed-api-openapi.yml
- filename: looker-studio-manifest-api-openapi.yml
  format: yaml
  label: Looker Studio Manifest API
  slug: looker-studio-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-manifest-api-openapi.yml
- filename: looker-studio-permissions-api-openapi.yml
  format: yaml
  label: Looker Studio Permissions API
  slug: looker-studio-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-permissions-api-openapi.yml
- filename: looker-studio-reports-api-openapi.yml
  format: yaml
  label: Looker Studio Reports API
  slug: looker-studio-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-reports-api-openapi.yml
- filename: looker-studio-schema-api-openapi.yml
  format: yaml
  label: Looker Studio Schema API
  slug: looker-studio-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-schema-api-openapi.yml
- filename: looker-studio-visualization-api-openapi.yml
  format: yaml
  label: Looker Studio Visualization API
  slug: looker-studio-visualization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-visualization-api-openapi.yml
- filename: looker-studio-o-embed-api-openapi.yml
  format: yaml
  label: Looker Studio o Embed API
  slug: looker-studio-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looker-studio/openapi/looker-studio-o-embed-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 08:35:58 2027 GMT
  host: console.cloud.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: lookerstudio.google.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: developers.google.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Looker Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Looker Studio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Looker Studio
provider_slug: looker-studio
slug: looker-studio-domain-security
source_filename: looker-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: console.cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:35:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lookerstudio.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: false\n- host: developers.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/looker-studio/security/looker-studio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Business Intelligence
- Dashboards
- Data Visualization
- Google
- Reports
---
