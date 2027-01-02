---
api_specs:
- filename: abyssale-com-auth-api-openapi.yml
  format: yaml
  label: Abyssale Auth API
  slug: abyssale-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-auth-api-openapi.yml
- filename: abyssale-com-credits-api-openapi.yml
  format: yaml
  label: Abyssale Credits API
  slug: abyssale-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-credits-api-openapi.yml
- filename: abyssale-com-design-duplication-requests-api-openapi.yml
  format: yaml
  label: Abyssale Design Duplication Requests API
  slug: abyssale-com-design-duplication-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-design-duplication-requests-api-openapi.yml
- filename: abyssale-com-designs-api-openapi.yml
  format: yaml
  label: Abyssale Designs API
  slug: abyssale-com-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-designs-api-openapi.yml
- filename: abyssale-com-examples-api-openapi.yml
  format: yaml
  label: Abyssale Examples API
  slug: abyssale-com-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-examples-api-openapi.yml
- filename: abyssale-com-export-abyssale-api-openapi.yml
  format: yaml
  label: Abyssale Export Abyssale API
  slug: abyssale-com-export-abyssale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-export-abyssale-api-openapi.yml
- filename: abyssale-com-fonts-api-openapi.yml
  format: yaml
  label: Abyssale Fonts API
  slug: abyssale-com-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-fonts-api-openapi.yml
- filename: abyssale-com-images-api-openapi.yml
  format: yaml
  label: Abyssale Images API
  slug: abyssale-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-images-api-openapi.yml
- filename: abyssale-com-projects-api-openapi.yml
  format: yaml
  label: Abyssale Projects API
  slug: abyssale-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-projects-api-openapi.yml
- filename: abyssale-com-workspace-template-categories-api-openapi.yml
  format: yaml
  label: Abyssale Workspace Template Categories API
  slug: abyssale-com-workspace-template-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-workspace-template-categories-api-openapi.yml
- filename: abyssale-com-workspace-templates-api-openapi.yml
  format: yaml
  label: Abyssale Workspace Templates API
  slug: abyssale-com-workspace-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abyssale-com/openapi/abyssale-com-workspace-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: abyssale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  2 13:59:29 2027 GMT
  host: www.abyssale.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 13:22:30 2027 GMT
  host: developers.abyssale.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 21 00:33:07 2027 GMT
  host: api.abyssale.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Abyssale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abyssale, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Abyssale
provider_slug: abyssale-com
slug: abyssale-com-domain-security
source_filename: abyssale-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abyssale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 13:59:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.abyssale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:22:30 2027 GMT\n  hsts: false\n- host: api.abyssale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 00:33:07 2027 GMT\n  hsts: null\ndomains:\n- domain: abyssale.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abyssale-com/security/abyssale-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Creative Automation
- Marketing
- Agencies
- Visual-Production
- Software-as-a-Service
---
