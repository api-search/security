---
api_specs:
- filename: autoleadstar-activities-api-openapi.yml
  format: yaml
  label: AutoLeadStar Activities API
  slug: autoleadstar-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-activities-api-openapi.yml
- filename: autoleadstar-appointments-api-openapi.yml
  format: yaml
  label: AutoLeadStar Appointments API
  slug: autoleadstar-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-appointments-api-openapi.yml
- filename: autoleadstar-audiences-api-openapi.yml
  format: yaml
  label: AutoLeadStar Audiences API
  slug: autoleadstar-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-audiences-api-openapi.yml
- filename: autoleadstar-consents-api-openapi.yml
  format: yaml
  label: AutoLeadStar Consents API
  slug: autoleadstar-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-consents-api-openapi.yml
- filename: autoleadstar-leads-api-openapi.yml
  format: yaml
  label: AutoLeadStar Leads API
  slug: autoleadstar-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-leads-api-openapi.yml
- filename: autoleadstar-shoppers-api-openapi.yml
  format: yaml
  label: AutoLeadStar Shoppers API
  slug: autoleadstar-shoppers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-shoppers-api-openapi.yml
- filename: autoleadstar-tasks-api-openapi.yml
  format: yaml
  label: AutoLeadStar Tasks API
  slug: autoleadstar-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoleadstar/openapi/autoleadstar-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fullpath.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
  - twilio
hosts:
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: www.fullpath.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: developers.fullpath.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.fullpath.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AutoLeadStar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoLeadStar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AutoLeadStar
provider_slug: autoleadstar
slug: autoleadstar-domain-security
source_filename: autoleadstar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fullpath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: false\n- host: developers.fullpath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.fullpath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fullpath.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/autoleadstar/security/autoleadstar-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Customer Data Platform
- Marketing Automation
- Dealership
- Advertising
- Artificial Intelligence
- Consent Management
- CRM
- Israel
---
