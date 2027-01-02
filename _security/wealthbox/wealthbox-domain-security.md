---
api_specs:
- filename: wealthbox-activity-api-openapi.yml
  format: yaml
  label: Wealthbox Activity API
  slug: wealthbox-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-activity-api-openapi.yml
- filename: wealthbox-contacts-api-openapi.yml
  format: yaml
  label: Wealthbox Contacts API
  slug: wealthbox-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-contacts-api-openapi.yml
- filename: wealthbox-events-api-openapi.yml
  format: yaml
  label: Wealthbox Events API
  slug: wealthbox-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-events-api-openapi.yml
- filename: wealthbox-notes-api-openapi.yml
  format: yaml
  label: Wealthbox Notes API
  slug: wealthbox-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-notes-api-openapi.yml
- filename: wealthbox-opportunities-api-openapi.yml
  format: yaml
  label: Wealthbox Opportunities API
  slug: wealthbox-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-opportunities-api-openapi.yml
- filename: wealthbox-profile-api-openapi.yml
  format: yaml
  label: Wealthbox Profile API
  slug: wealthbox-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-profile-api-openapi.yml
- filename: wealthbox-tasks-api-openapi.yml
  format: yaml
  label: Wealthbox Tasks API
  slug: wealthbox-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-tasks-api-openapi.yml
- filename: wealthbox-teams-api-openapi.yml
  format: yaml
  label: Wealthbox Teams API
  slug: wealthbox-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-teams-api-openapi.yml
- filename: wealthbox-users-api-openapi.yml
  format: yaml
  label: Wealthbox Users API
  slug: wealthbox-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-users-api-openapi.yml
- filename: wealthbox-workflows-api-openapi.yml
  format: yaml
  label: Wealthbox Workflows API
  slug: wealthbox-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealthbox/openapi/wealthbox-workflows-api-openapi.yml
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
  domain: wealthbox.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crmworkspace.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - openai
  - zoom
hosts:
- cert_expires: Jan 27 12:51:27 2027 GMT
  host: www.wealthbox.com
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
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: dev.wealthbox.com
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
- cert_expires: Feb 13 17:36:21 2027 GMT
  host: api.crmworkspace.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wealthbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wealthbox, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wealthbox
provider_slug: wealthbox
slug: wealthbox-domain-security
source_filename: wealthbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wealthbox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:51:27 2027 GMT\n  hsts: false\n- host: dev.wealthbox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.crmworkspace.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:36:21 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: wealthbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  -\
  \ google\n  - microsoft\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: crmworkspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wealthbox/security/wealthbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Financial Advisors
- Wealth Management
- Contact Management
- Workflow Automation
- Software-as-a-Service
---
