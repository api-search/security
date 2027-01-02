---
api_specs:
- filename: salesforce-commerce-cloud-shopper-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Shopper API
  slug: salesforce-commerce-cloud-shopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-shopper-api-openapi.yml
- filename: salesforce-commerce-cloud-tenants-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Tenants API
  slug: salesforce-commerce-cloud-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-tenants-api-openapi.yml
- filename: salesforce-commerce-cloud-turnstile-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Turnstile API
  slug: salesforce-commerce-cloud-turnstile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-turnstile-api-openapi.yml
- filename: salesforce-commerce-cloud-organizations-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Organizations API
  slug: salesforce-commerce-cloud-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-organizations-api-openapi.yml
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
  domain: salesforce.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - notion
  - stripe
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
  domain: demandware.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.salesforce.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: developer.salesforce.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <instance>.demandware.net
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Salesforce Commerce Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesforce Commerce Cloud, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Salesforce Commerce Cloud
provider_slug: salesforce-commerce-cloud
slug: salesforce-commerce-cloud-domain-security
source_filename: salesforce-commerce-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\n- host: <instance>.demandware.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: salesforce.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - notion\n  - stripe\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: demandware.net\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesforce-commerce-cloud/security/salesforce-commerce-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Commerce
- E-Commerce
- Headless Commerce
- Salesforce
- B2C Commerce
- B2B Commerce
- Demandware
---
