---
api_specs:
- filename: osano-cmp-api-openapi.yml
  format: yaml
  label: Osano Cmp API
  slug: osano-cmp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-cmp-api-openapi.yml
- filename: osano-cmprules-api-openapi.yml
  format: yaml
  label: Osano Cmp Rules API
  slug: osano-cmprules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-cmprules-api-openapi.yml
- filename: osano-collections-api-openapi.yml
  format: yaml
  label: Osano Collections API
  slug: osano-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-collections-api-openapi.yml
- filename: osano-config-api-openapi.yml
  format: yaml
  label: Osano Config API
  slug: osano-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-config-api-openapi.yml
- filename: osano-connectors-api-openapi.yml
  format: yaml
  label: Osano Connectors API
  slug: osano-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-connectors-api-openapi.yml
- filename: osano-consent-profiles-api-openapi.yml
  format: yaml
  label: Osano Consent Profiles API
  slug: osano-consent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-consent-profiles-api-openapi.yml
- filename: osano-consents-api-openapi.yml
  format: yaml
  label: Osano Consents API
  slug: osano-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-consents-api-openapi.yml
- filename: osano-customerinsights-api-openapi.yml
  format: yaml
  label: Osano Customer Insights API
  slug: osano-customerinsights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-customerinsights-api-openapi.yml
- filename: osano-dsar-api-openapi.yml
  format: yaml
  label: Osano Dsar API
  slug: osano-dsar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-dsar-api-openapi.yml
- filename: osano-dsaractionitems-api-openapi.yml
  format: yaml
  label: Osano Dsar Action Items API
  slug: osano-dsaractionitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-dsaractionitems-api-openapi.yml
- filename: osano-sessions-api-openapi.yml
  format: yaml
  label: Osano Sessions API
  slug: osano-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-sessions-api-openapi.yml
- filename: osano-subjectrightsportal-api-openapi.yml
  format: yaml
  label: Osano Subject Rights Portal API
  slug: osano-subjectrightsportal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-subjectrightsportal-api-openapi.yml
- filename: osano-subjects-api-openapi.yml
  format: yaml
  label: Osano Subjects API
  slug: osano-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-subjects-api-openapi.yml
- filename: osano-token-api-openapi.yml
  format: yaml
  label: Osano Token API
  slug: osano-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-token-api-openapi.yml
- filename: osano-unified-consent-core-api-api-openapi.yml
  format: yaml
  label: Osano Unified Consent Core API
  slug: osano-unified-consent-core-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-unified-consent-core-api-api-openapi.yml
- filename: osano-data-discovery-api-openapi.yml
  format: yaml
  label: Osano Data Discovery API
  slug: osano-data-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osano/openapi/osano-data-discovery-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: osano.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Feb 13 21:50:49 2027 GMT
  host: www.osano.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: developers.osano.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: cmp.osano.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Osano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Osano, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Osano
provider_slug: osano
slug: osano-domain-security
source_filename: osano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.osano.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:50:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.osano.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cmp.osano.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: osano.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/osano/security/osano-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Privacy
- Consent Management
- Compliance
- GDPR
- CCPA
- Cookie Consent
- Subject Rights
- Data Mapping
- Vendor Risk
- Privacy Assessments
- Governance Risk Compliance
---
