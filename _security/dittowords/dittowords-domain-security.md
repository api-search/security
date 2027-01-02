---
api_specs:
- filename: dittowords-activity-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Activity API
  slug: dittowords-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-activity-api-openapi.yml
- filename: dittowords-component-folders-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Component Folders API
  slug: dittowords-component-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-component-folders-api-openapi.yml
- filename: dittowords-components-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Components API
  slug: dittowords-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-components-api-openapi.yml
- filename: dittowords-components-folders-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Components Folders API
  slug: dittowords-components-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-components-folders-api-openapi.yml
- filename: dittowords-project-blocks-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Project Blocks API
  slug: dittowords-project-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-project-blocks-api-openapi.yml
- filename: dittowords-projects-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Projects API
  slug: dittowords-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-projects-api-openapi.yml
- filename: dittowords-statuses-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Statuses API
  slug: dittowords-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-statuses-api-openapi.yml
- filename: dittowords-text-items-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Text Items API
  slug: dittowords-text-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-text-items-api-openapi.yml
- filename: dittowords-variables-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Variables API
  slug: dittowords-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-variables-api-openapi.yml
- filename: dittowords-variants-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Variants API
  slug: dittowords-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-variants-api-openapi.yml
- filename: dittowords-styleguides-api-openapi.yml
  format: yaml
  label: Ditto (dittowords.com) Styleguides API
  slug: dittowords-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dittowords/openapi/dittowords-styleguides-api-openapi.yml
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
  domain: dittowords.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: Jan 31 23:21:22 2027 GMT
  host: www.dittowords.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:27:43 2027 GMT
  host: developer.dittowords.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 13:07:23 2027 GMT
  host: api.dittowords.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ditto (dittowords.com) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ditto (dittowords.com), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ditto (dittowords.com)
provider_slug: dittowords
slug: dittowords-domain-security
source_filename: dittowords-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dittowords.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:21:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.dittowords.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:27:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dittowords.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  1 13:07:23 2027 GMT\n  hsts: null\ndomains:\n- domain: dittowords.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dittowords/security/dittowords-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Content
- Localization
- Software-as-a-Service
---
