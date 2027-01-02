---
api_specs:
- filename: 4chems-com-authz-api-openapi.yml
  format: yaml
  label: 4chems Authz API
  slug: 4chems-com-authz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-authz-api-openapi.yml
- filename: 4chems-com-billing-api-openapi.yml
  format: yaml
  label: 4chems Billing API
  slug: 4chems-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-billing-api-openapi.yml
- filename: 4chems-com-catalog-api-openapi.yml
  format: yaml
  label: 4chems Catalog API
  slug: 4chems-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-catalog-api-openapi.yml
- filename: 4chems-com-consents-api-openapi.yml
  format: yaml
  label: 4chems Consents API
  slug: 4chems-com-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-consents-api-openapi.yml
- filename: 4chems-com-customer-api-openapi.yml
  format: yaml
  label: 4chems Customer API
  slug: 4chems-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-customer-api-openapi.yml
- filename: 4chems-com-infra-operations-api-openapi.yml
  format: yaml
  label: 4chems Infra Operations API
  slug: 4chems-com-infra-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-infra-operations-api-openapi.yml
- filename: 4chems-com-infrastructure-api-openapi.yml
  format: yaml
  label: 4chems Infrastructure API
  slug: 4chems-com-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-infrastructure-api-openapi.yml
- filename: 4chems-com-inquiries-api-openapi.yml
  format: yaml
  label: 4chems Inquiries API
  slug: 4chems-com-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-inquiries-api-openapi.yml
- filename: 4chems-com-invitations-api-openapi.yml
  format: yaml
  label: 4chems Invitations API
  slug: 4chems-com-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-invitations-api-openapi.yml
- filename: 4chems-com-onboarding-api-openapi.yml
  format: yaml
  label: 4chems Onboarding API
  slug: 4chems-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-onboarding-api-openapi.yml
- filename: 4chems-com-operations-api-openapi.yml
  format: yaml
  label: 4chems Operations API
  slug: 4chems-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-operations-api-openapi.yml
- filename: 4chems-com-reference-api-openapi.yml
  format: yaml
  label: 4chems Reference API
  slug: 4chems-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-reference-api-openapi.yml
- filename: 4chems-com-tenants-api-openapi.yml
  format: yaml
  label: 4chems Tenants API
  slug: 4chems-com-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-tenants-api-openapi.yml
- filename: 4chems-com-trials-api-openapi.yml
  format: yaml
  label: 4chems Trials API
  slug: 4chems-com-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/4chems-com/openapi/4chems-com-trials-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 4chems.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.4chems.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 24 16:54:46 2027 GMT
  host: api.4chems.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 4chems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 4chems, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: 4chems
provider_slug: 4chems-com
slug: 4chems-com-domain-security
source_filename: 4chems-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.4chems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.4chems.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:54:46 2027 GMT\n  hsts: null\ndomains:\n- domain: 4chems.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/4chems-com/security/4chems-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Chemicals
- Regulatory
- Artificial Intelligence
- Hosting
- Consulting
- EU
---
