---
api_specs:
- filename: growthspace-admin-api-openapi.yml
  format: yaml
  label: GrowthSpace Admin API
  slug: growthspace-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-admin-api-openapi.yml
- filename: growthspace-ah-api-openapi.yml
  format: yaml
  label: GrowthSpace Ah API
  slug: growthspace-ah-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-ah-api-openapi.yml
- filename: growthspace-growthspace-engineering-public-api-management-api-openapi.yml
  format: yaml
  label: GrowthSpace @growthspace Engineering/public Api Management API
  slug: growthspace-growthspace-engineering-public-api-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-growthspace-engineering-public-api-management-api-openapi.yml
- filename: growthspace-healthz-api-openapi.yml
  format: yaml
  label: GrowthSpace Healthz API
  slug: growthspace-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-healthz-api-openapi.yml
- filename: growthspace-public-api-openapi.yml
  format: yaml
  label: GrowthSpace Public API
  slug: growthspace-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-public-api-openapi.yml
- filename: growthspace-up-time-check-api-openapi.yml
  format: yaml
  label: GrowthSpace Up Time Check API
  slug: growthspace-up-time-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growthspace/openapi/growthspace-up-time-check-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: growthspace.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appspot.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 16:08:17 2027 GMT
  host: www.growthspace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:33:50 2027 GMT
  host: public-api-management-dot-growthspace-246311.oa.r.appspot.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GrowthSpace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrowthSpace, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GrowthSpace
provider_slug: growthspace
slug: growthspace-domain-security
source_filename: growthspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.growthspace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:08:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api-management-dot-growthspace-246311.oa.r.appspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:33:50 2027 GMT\n  hsts: null\ndomains:\n- domain: growthspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: appspot.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n\
  \  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growthspace/security/growthspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Learning and Development
- Talent Development
- Human Resources
- Coaching
- Employee Experience
- Skills
- Workforce
- Enterprise Software
- Artificial Intelligence
---
