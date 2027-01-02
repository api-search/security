---
api_specs:
- filename: cosuno-awarded-bids-api-openapi.yml
  format: yaml
  label: Cosuno Awarded Bids API
  slug: cosuno-awarded-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-awarded-bids-api-openapi.yml
- filename: cosuno-bid-package-custom-fields-api-openapi.yml
  format: yaml
  label: Cosuno Bid Package Custom Fields API
  slug: cosuno-bid-package-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-bid-package-custom-fields-api-openapi.yml
- filename: cosuno-bid-packages-api-openapi.yml
  format: yaml
  label: Cosuno Bid Packages API
  slug: cosuno-bid-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-bid-packages-api-openapi.yml
- filename: cosuno-bid-requests-api-openapi.yml
  format: yaml
  label: Cosuno Bid Requests API
  slug: cosuno-bid-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-bid-requests-api-openapi.yml
- filename: cosuno-bids-api-openapi.yml
  format: yaml
  label: Cosuno Bids API
  slug: cosuno-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-bids-api-openapi.yml
- filename: cosuno-company-api-openapi.yml
  format: yaml
  label: Cosuno Company API
  slug: cosuno-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-company-api-openapi.yml
- filename: cosuno-current-user-api-openapi.yml
  format: yaml
  label: Cosuno Current User API
  slug: cosuno-current-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-current-user-api-openapi.yml
- filename: cosuno-offices-api-openapi.yml
  format: yaml
  label: Cosuno Offices API
  slug: cosuno-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-offices-api-openapi.yml
- filename: cosuno-project-costs-api-openapi.yml
  format: yaml
  label: Cosuno Project Costs API
  slug: cosuno-project-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-project-costs-api-openapi.yml
- filename: cosuno-project-custom-fields-api-openapi.yml
  format: yaml
  label: Cosuno Project Custom Fields API
  slug: cosuno-project-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-project-custom-fields-api-openapi.yml
- filename: cosuno-projects-api-openapi.yml
  format: yaml
  label: Cosuno Projects API
  slug: cosuno-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-projects-api-openapi.yml
- filename: cosuno-subcontractor-custom-fields-api-openapi.yml
  format: yaml
  label: Cosuno Subcontractor Custom Fields API
  slug: cosuno-subcontractor-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-subcontractor-custom-fields-api-openapi.yml
- filename: cosuno-subcontractor-reviews-api-openapi.yml
  format: yaml
  label: Cosuno Subcontractor Reviews API
  slug: cosuno-subcontractor-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-subcontractor-reviews-api-openapi.yml
- filename: cosuno-subcontractors-api-openapi.yml
  format: yaml
  label: Cosuno Subcontractors API
  slug: cosuno-subcontractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-subcontractors-api-openapi.yml
- filename: cosuno-users-api-openapi.yml
  format: yaml
  label: Cosuno Users API
  slug: cosuno-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-users-api-openapi.yml
- filename: cosuno-webhooks-api-openapi.yml
  format: yaml
  label: Cosuno Webhooks API
  slug: cosuno-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-webhooks-api-openapi.yml
- filename: cosuno-work-categories-api-openapi.yml
  format: yaml
  label: Cosuno Work Categories API
  slug: cosuno-work-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosuno/openapi/cosuno-work-categories-api-openapi.yml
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
  domain: cosuno.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.cosuno.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.cosuno.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cosuno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cosuno, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cosuno
provider_slug: cosuno
slug: cosuno-domain-security
source_filename: cosuno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cosuno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cosuno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cosuno.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cosuno/security/cosuno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- Marketplace
- Artificial Intelligence
- Tendering
- Germany
---
