---
api_specs:
- filename: salesforce-net-zero-cloud-carbon-emissions-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Carbon Emissions API
  slug: salesforce-net-zero-cloud-carbon-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-carbon-emissions-api-openapi.yml
- filename: salesforce-net-zero-cloud-emission-factors-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Emission Factors API
  slug: salesforce-net-zero-cloud-emission-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-emission-factors-api-openapi.yml
- filename: salesforce-net-zero-cloud-energy-consumption-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Energy Consumption API
  slug: salesforce-net-zero-cloud-energy-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-energy-consumption-api-openapi.yml
- filename: salesforce-net-zero-cloud-esg-reporting-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud ESG Reporting API
  slug: salesforce-net-zero-cloud-esg-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-esg-reporting-api-openapi.yml
- filename: salesforce-net-zero-cloud-sustainability-goals-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Sustainability Goals API
  slug: salesforce-net-zero-cloud-sustainability-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-sustainability-goals-api-openapi.yml
- filename: salesforce-net-zero-cloud-waste-management-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Waste Management API
  slug: salesforce-net-zero-cloud-waste-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-waste-management-api-openapi.yml
- filename: salesforce-net-zero-cloud-water-usage-api-openapi.yml
  format: yaml
  label: Salesforce Net Zero Cloud Water Usage API
  slug: salesforce-net-zero-cloud-water-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-net-zero-cloud/openapi/salesforce-net-zero-cloud-water-usage-api-openapi.yml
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
- host: yourinstance.my.salesforce.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Salesforce Net Zero Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesforce Net Zero Cloud, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Salesforce Net Zero Cloud
provider_slug: salesforce-net-zero-cloud
slug: salesforce-net-zero-cloud-domain-security
source_filename: salesforce-net-zero-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\n- host: yourinstance.my.salesforce.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: salesforce.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - notion\n  - stripe\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesforce-net-zero-cloud/security/salesforce-net-zero-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Carbon Accounting
- Carbon Emissions
- Climate
- Environmental
- ESG
- Net Zero
- Sustainability
---
