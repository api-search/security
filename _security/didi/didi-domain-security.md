---
api_specs:
- filename: didi-approval-api-openapi.yml
  format: yaml
  label: Didi Approval API
  slug: didi-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-approval-api-openapi.yml
- filename: didi-auth-api-openapi.yml
  format: yaml
  label: Didi Auth API
  slug: didi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-auth-api-openapi.yml
- filename: didi-auth2-api-openapi.yml
  format: yaml
  label: Didi Auth2 API
  slug: didi-auth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-auth2-api-openapi.yml
- filename: didi-bill-api-openapi.yml
  format: yaml
  label: Didi Bill API
  slug: didi-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-bill-api-openapi.yml
- filename: didi-budgetcenter-api-openapi.yml
  format: yaml
  label: Didi Budget Center API
  slug: didi-budgetcenter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-budgetcenter-api-openapi.yml
- filename: didi-city-api-openapi.yml
  format: yaml
  label: Didi City API
  slug: didi-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-city-api-openapi.yml
- filename: didi-extend-api-openapi.yml
  format: yaml
  label: Didi Extend API
  slug: didi-extend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-extend-api-openapi.yml
- filename: didi-member-api-openapi.yml
  format: yaml
  label: Didi Member API
  slug: didi-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-member-api-openapi.yml
- filename: didi-order-api-openapi.yml
  format: yaml
  label: Didi Order API
  slug: didi-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-order-api-openapi.yml
- filename: didi-rank-api-openapi.yml
  format: yaml
  label: Didi Rank API
  slug: didi-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-rank-api-openapi.yml
- filename: didi-regulation-api-openapi.yml
  format: yaml
  label: Didi Regulation API
  slug: didi-regulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-regulation-api-openapi.yml
- filename: didi-role-api-openapi.yml
  format: yaml
  label: Didi Role API
  slug: didi-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-role-api-openapi.yml
- filename: didi-traveler-api-openapi.yml
  format: yaml
  label: Didi Traveler API
  slug: didi-traveler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-traveler-api-openapi.yml
- filename: didi-legal-entity-api-openapi.yml
  format: yaml
  label: Didi Legal Entity API
  slug: didi-legal-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-legal-entity-api-openapi.yml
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
  dnssec_validated: false
  domain: didiglobal.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xiaojukeji.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.didiglobal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: opendocs.xiaojukeji.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.es.xiaojukeji.com
  hsts: true
  hsts_max_age: 600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Didi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Didi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Didi
provider_slug: didi
slug: didi-domain-security
source_filename: didi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.didiglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: false\n- host: opendocs.xiaojukeji.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\n- host: api.es.xiaojukeji.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 600\ndomains:\n- domain: didiglobal.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: xiaojukeji.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/didi/security/didi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Mobility
- Ride Hailing
- Transportation
- Enterprise Travel
- Expense Management
- OAuth
- Authentication
- Autonomous Driving
- Robotaxi
- Self-Driving
---
