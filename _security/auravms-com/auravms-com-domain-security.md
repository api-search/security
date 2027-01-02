---
api_specs:
- filename: auravms-com-analytics-export-api-openapi.yml
  format: yaml
  label: AuraVMS Analytics & Export API
  slug: auravms-com-analytics-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-analytics-export-api-openapi.yml
- filename: auravms-com-api-key-management-api-openapi.yml
  format: yaml
  label: AuraVMS API Key Management API
  slug: auravms-com-api-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-api-key-management-api-openapi.yml
- filename: auravms-com-attachments-api-openapi.yml
  format: yaml
  label: AuraVMS Attachments API
  slug: auravms-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-attachments-api-openapi.yml
- filename: auravms-com-authentication-api-openapi.yml
  format: yaml
  label: AuraVMS Authentication API
  slug: auravms-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-authentication-api-openapi.yml
- filename: auravms-com-discovery-api-openapi.yml
  format: yaml
  label: AuraVMS Discovery API
  slug: auravms-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-discovery-api-openapi.yml
- filename: auravms-com-draft-rfqs-api-openapi.yml
  format: yaml
  label: AuraVMS Draft RFQs API
  slug: auravms-com-draft-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-draft-rfqs-api-openapi.yml
- filename: auravms-com-feedback-api-openapi.yml
  format: yaml
  label: AuraVMS Feedback API
  slug: auravms-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-feedback-api-openapi.yml
- filename: auravms-com-reference-data-api-openapi.yml
  format: yaml
  label: AuraVMS Reference Data API
  slug: auravms-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-reference-data-api-openapi.yml
- filename: auravms-com-rfq-lifecycle-api-openapi.yml
  format: yaml
  label: AuraVMS RFQ Lifecycle API
  slug: auravms-com-rfq-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-rfq-lifecycle-api-openapi.yml
- filename: auravms-com-supplier-management-api-openapi.yml
  format: yaml
  label: AuraVMS Supplier Management API
  slug: auravms-com-supplier-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravms-com/openapi/auravms-com-supplier-management-api-openapi.yml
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
  domain: auravms.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:54:12 2027 GMT
  host: auravms.com
  hsts: false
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
- cert_expires: Feb  8 16:01:40 2027 GMT
  host: www.auravms.com
  hsts: false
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
- cert_expires: Feb  8 16:37:28 2027 GMT
  host: api.auravms.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AuraVMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AuraVMS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AuraVMS
provider_slug: auravms-com
slug: auravms-com-domain-security
source_filename: auravms-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: auravms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:54:12 2027 GMT\n  hsts: false\n- host: www.auravms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:01:40 2027 GMT\n  hsts: false\n- host: api.auravms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:37:28 2027 GMT\n  hsts: null\ndomains:\n- domain: auravms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/auravms-com/security/auravms-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Procurement
- RFQ
- Small Business
- Artificial Intelligence
---
