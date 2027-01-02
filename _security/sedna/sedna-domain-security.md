---
api_specs:
- filename: sedna-authentication-api-openapi.yml
  format: yaml
  label: SEDNA Authentication API
  slug: sedna-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-authentication-api-openapi.yml
- filename: sedna-category-tag-api-api-openapi.yml
  format: yaml
  label: SEDNA Category Tag API
  slug: sedna-category-tag-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-category-tag-api-api-openapi.yml
- filename: sedna-comment-api-api-openapi.yml
  format: yaml
  label: SEDNA Comment API
  slug: sedna-comment-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-comment-api-api-openapi.yml
- filename: sedna-company-api-api-openapi.yml
  format: yaml
  label: SEDNA Company API
  slug: sedna-company-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-company-api-api-openapi.yml
- filename: sedna-contact-api-api-openapi.yml
  format: yaml
  label: SEDNA Contact API
  slug: sedna-contact-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-contact-api-api-openapi.yml
- filename: sedna-document-api-api-openapi.yml
  format: yaml
  label: SEDNA Document API
  slug: sedna-document-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-document-api-api-openapi.yml
- filename: sedna-download-api-api-openapi.yml
  format: yaml
  label: SEDNA Download API
  slug: sedna-download-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-download-api-api-openapi.yml
- filename: sedna-event-api-api-openapi.yml
  format: yaml
  label: SEDNA Event API
  slug: sedna-event-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-event-api-api-openapi.yml
- filename: sedna-job-reference-api-api-openapi.yml
  format: yaml
  label: SEDNA Job Reference API
  slug: sedna-job-reference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-job-reference-api-api-openapi.yml
- filename: sedna-keyword-api-api-openapi.yml
  format: yaml
  label: SEDNA Keyword API
  slug: sedna-keyword-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-keyword-api-api-openapi.yml
- filename: sedna-message-api-api-openapi.yml
  format: yaml
  label: SEDNA Message API
  slug: sedna-message-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-message-api-api-openapi.yml
- filename: sedna-saved-search-api-api-openapi.yml
  format: yaml
  label: SEDNA Saved Search API
  slug: sedna-saved-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-saved-search-api-api-openapi.yml
- filename: sedna-team-api-api-openapi.yml
  format: yaml
  label: SEDNA Team API
  slug: sedna-team-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-team-api-api-openapi.yml
- filename: sedna-template-api-api-openapi.yml
  format: yaml
  label: SEDNA Template API
  slug: sedna-template-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-template-api-api-openapi.yml
- filename: sedna-user-api-api-openapi.yml
  format: yaml
  label: SEDNA User API
  slug: sedna-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-user-api-api-openapi.yml
- filename: sedna-vessel-api-api-openapi.yml
  format: yaml
  label: SEDNA Vessel API
  slug: sedna-vessel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-vessel-api-api-openapi.yml
- filename: sedna-workflow-api-api-openapi.yml
  format: yaml
  label: SEDNA Workflow API
  slug: sedna-workflow-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedna/openapi/sedna-workflow-api-api-openapi.yml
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
  domain: sedna.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sednanetwork.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 23:25:10 2027 GMT
  host: sedna.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:45:07 2027 GMT
  host: developers.sedna.com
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
- host: example.sednanetwork.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SEDNA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEDNA, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SEDNA
provider_slug: sedna
slug: sedna-domain-security
source_filename: sedna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sedna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:25:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.sedna.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: example.sednanetwork.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sedna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: sednanetwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sedna/security/sedna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- Maritime
- Email
- Communications
- Workflows
- Commodity Trading
- Logistics
- Messaging
---
