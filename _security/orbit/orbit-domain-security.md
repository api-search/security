---
api_specs:
- filename: orbit-activities-api-openapi.yml
  format: yaml
  label: Orbit Activities API
  slug: orbit-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-activities-api-openapi.yml
- filename: orbit-activity-types-api-openapi.yml
  format: yaml
  label: Orbit Activity Types API
  slug: orbit-activity-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-activity-types-api-openapi.yml
- filename: orbit-members-api-openapi.yml
  format: yaml
  label: Orbit Members API
  slug: orbit-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-members-api-openapi.yml
- filename: orbit-notes-api-openapi.yml
  format: yaml
  label: Orbit Notes API
  slug: orbit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-notes-api-openapi.yml
- filename: orbit-organizations-api-openapi.yml
  format: yaml
  label: Orbit Organizations API
  slug: orbit-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-organizations-api-openapi.yml
- filename: orbit-reports-api-openapi.yml
  format: yaml
  label: Orbit Reports API
  slug: orbit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-reports-api-openapi.yml
- filename: orbit-users-api-openapi.yml
  format: yaml
  label: Orbit Users API
  slug: orbit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-users-api-openapi.yml
- filename: orbit-webhooks-api-openapi.yml
  format: yaml
  label: Orbit Webhooks API
  slug: orbit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-webhooks-api-openapi.yml
- filename: orbit-workspaces-api-openapi.yml
  format: yaml
  label: Orbit Workspaces API
  slug: orbit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbit/openapi/orbit-workspaces-api-openapi.yml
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
  domain: orbit.love
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: archive.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 23:35:05 2027 GMT
  host: orbit.love
  hsts: null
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
- cert_expires: Feb 20 23:35:05 2027 GMT
  host: app.orbit.love
  hsts: null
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
- cert_expires: Feb  9 22:02:42 2027 GMT
  host: web.archive.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orbit, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Orbit
provider_slug: orbit
slug: orbit-domain-security
source_filename: orbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orbit.love\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:35:05 2027 GMT\n  hsts: null\n- host: app.orbit.love\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:35:05 2027 GMT\n  hsts: null\n- host: web.archive.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:02:42 2027 GMT\n  hsts: false\ndomains:\n- domain: orbit.love\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: archive.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orbit/security/orbit-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Developer Relations
- Community Intelligence
- Dev Rel
- Community Management
- Member Tracking
- Community Analytics
- Open Source
- Developer Engagement
- Defunct
---
