---
api_specs:
- filename: luminance-accounts-api-openapi.yml
  format: yaml
  label: Luminance Accounts API
  slug: luminance-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-accounts-api-openapi.yml
- filename: luminance-annotation-source-relations-api-openapi.yml
  format: yaml
  label: Luminance Annotation Source Relations API
  slug: luminance-annotation-source-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-annotation-source-relations-api-openapi.yml
- filename: luminance-annotation-sources-api-openapi.yml
  format: yaml
  label: Luminance Annotation Sources API
  slug: luminance-annotation-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-annotation-sources-api-openapi.yml
- filename: luminance-annotation-types-api-openapi.yml
  format: yaml
  label: Luminance Annotation Types API
  slug: luminance-annotation-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-annotation-types-api-openapi.yml
- filename: luminance-annotations-api-openapi.yml
  format: yaml
  label: Luminance Annotations API
  slug: luminance-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-annotations-api-openapi.yml
- filename: luminance-contract-creation-api-openapi.yml
  format: yaml
  label: Luminance Contract Creation API
  slug: luminance-contract-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-contract-creation-api-openapi.yml
- filename: luminance-document-templates-api-openapi.yml
  format: yaml
  label: Luminance Document Templates API
  slug: luminance-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-document-templates-api-openapi.yml
- filename: luminance-documents-api-openapi.yml
  format: yaml
  label: Luminance Documents API
  slug: luminance-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-documents-api-openapi.yml
- filename: luminance-folders-api-openapi.yml
  format: yaml
  label: Luminance Folders API
  slug: luminance-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-folders-api-openapi.yml
- filename: luminance-matter-versions-api-openapi.yml
  format: yaml
  label: Luminance Matter Versions API
  slug: luminance-matter-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-matter-versions-api-openapi.yml
- filename: luminance-matters-api-openapi.yml
  format: yaml
  label: Luminance Matters API
  slug: luminance-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-matters-api-openapi.yml
- filename: luminance-project-users-api-openapi.yml
  format: yaml
  label: Luminance Project Users API
  slug: luminance-project-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-project-users-api-openapi.yml
- filename: luminance-projects-api-openapi.yml
  format: yaml
  label: Luminance Projects API
  slug: luminance-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-projects-api-openapi.yml
- filename: luminance-reviews-api-openapi.yml
  format: yaml
  label: Luminance Reviews API
  slug: luminance-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-reviews-api-openapi.yml
- filename: luminance-root-api-openapi.yml
  format: yaml
  label: Luminance Root API
  slug: luminance-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-root-api-openapi.yml
- filename: luminance-search-api-openapi.yml
  format: yaml
  label: Luminance Search API
  slug: luminance-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-search-api-openapi.yml
- filename: luminance-system-api-openapi.yml
  format: yaml
  label: Luminance System API
  slug: luminance-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-system-api-openapi.yml
- filename: luminance-tasks-api-openapi.yml
  format: yaml
  label: Luminance Tasks API
  slug: luminance-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-tasks-api-openapi.yml
- filename: luminance-traffic-light-analysis-api-openapi.yml
  format: yaml
  label: Luminance Traffic Light Analysis API
  slug: luminance-traffic-light-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-traffic-light-analysis-api-openapi.yml
- filename: luminance-users-api-openapi.yml
  format: yaml
  label: Luminance Users API
  slug: luminance-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-users-api-openapi.yml
- filename: luminance-workflows-api-openapi.yml
  format: yaml
  label: Luminance Workflows API
  slug: luminance-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luminance/openapi/luminance-workflows-api-openapi.yml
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
  domain: luminance.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: www.luminance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 09:31:34 2027 GMT
  host: api.luminance.com
  hsts: true
  hsts_max_age: 2592000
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
- host: your-instance.app.luminance.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Luminance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luminance, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Luminance
provider_slug: luminance
slug: luminance-domain-security
source_filename: luminance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.luminance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.luminance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:31:34 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: your-instance.app.luminance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: luminance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/luminance/security/luminance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Legal
- Artificial Intelligence
- Contracts
- Contract Lifecycle Management
- Document Intelligence
- Compliance
- Legal Tech
- Enterprise Software
- Automation
---
