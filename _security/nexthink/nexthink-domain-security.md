---
api_specs:
- filename: nexthink-campaigns-api-openapi.yml
  format: yaml
  label: Nexthink Campaigns API
  slug: nexthink-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-campaigns-api-openapi.yml
- filename: nexthink-device-deletions-api-openapi.yml
  format: yaml
  label: Nexthink Device Deletions API
  slug: nexthink-device-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-device-deletions-api-openapi.yml
- filename: nexthink-enrichment-api-openapi.yml
  format: yaml
  label: Nexthink Enrichment API
  slug: nexthink-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-enrichment-api-openapi.yml
- filename: nexthink-execute-api-openapi.yml
  format: yaml
  label: Nexthink Execute API
  slug: nexthink-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-execute-api-openapi.yml
- filename: nexthink-export-api-openapi.yml
  format: yaml
  label: Nexthink Export API
  slug: nexthink-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-export-api-openapi.yml
- filename: nexthink-handoff-api-api-openapi.yml
  format: yaml
  label: Nexthink Handoff API
  slug: nexthink-handoff-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-handoff-api-api-openapi.yml
- filename: nexthink-remote-actions-api-openapi.yml
  format: yaml
  label: Nexthink Remote actions API
  slug: nexthink-remote-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-remote-actions-api-openapi.yml
- filename: nexthink-workflows-api-openapi.yml
  format: yaml
  label: Nexthink Workflows API
  slug: nexthink-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexthink/openapi/nexthink-workflows-api-openapi.yml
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
  domain: nexthink.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nexthink.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 15:47:38 2027 GMT
  host: www.nexthink.com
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
- cert_expires: Mar  8 07:47:30 2027 GMT
  host: docs.nexthink.com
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
- host: instance.api.us.nexthink.cloud
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nexthink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nexthink, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Nexthink
provider_slug: nexthink
slug: nexthink-domain-security
source_filename: nexthink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nexthink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:47:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nexthink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 07:47:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: instance.api.us.nexthink.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nexthink.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nexthink.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexthink/security/nexthink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Applications
- Digital Employee Experience
- Endpoint Analytics
- IT Operations
- Automation
- Observability
---
