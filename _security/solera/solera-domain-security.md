---
api_specs:
- filename: solera-assignment-api-openapi.yml
  format: yaml
  label: Solera Assignment API
  slug: solera-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-assignment-api-openapi.yml
- filename: solera-estimatereturn-api-openapi.yml
  format: yaml
  label: Solera Estimate Return API
  slug: solera-estimatereturn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-estimatereturn-api-openapi.yml
- filename: solera-getclaimimageresponse-api-openapi.yml
  format: yaml
  label: Solera Get Claim Image Response API
  slug: solera-getclaimimageresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getclaimimageresponse-api-openapi.yml
- filename: solera-getdocument-api-openapi.yml
  format: yaml
  label: Solera Get Document API
  slug: solera-getdocument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getdocument-api-openapi.yml
- filename: solera-getdocuments-api-openapi.yml
  format: yaml
  label: Solera Get Documents API
  slug: solera-getdocuments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getdocuments-api-openapi.yml
- filename: solera-getimage-api-openapi.yml
  format: yaml
  label: Solera Get Image API
  slug: solera-getimage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getimage-api-openapi.yml
- filename: solera-getvaluation-api-openapi.yml
  format: yaml
  label: Solera Get Valuation API
  slug: solera-getvaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getvaluation-api-openapi.yml
- filename: solera-getvaluationresponse-api-openapi.yml
  format: yaml
  label: Solera Get Valuation Response API
  slug: solera-getvaluationresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-getvaluationresponse-api-openapi.yml
- filename: solera-gicintegration-api-openapi.yml
  format: yaml
  label: Solera GIC Integration API
  slug: solera-gicintegration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-gicintegration-api-openapi.yml
- filename: solera-valuationreturn-api-openapi.yml
  format: yaml
  label: Solera Valuation Return API
  slug: solera-valuationreturn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-valuationreturn-api-openapi.yml
- filename: solera-version-api-openapi.yml
  format: yaml
  label: Solera Version API
  slug: solera-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solera/openapi/solera-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: solera.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audatex.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 10:30:55 2027 GMT
  host: www.solera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api-demo.audatex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Solera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solera, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Solera
provider_slug: solera
slug: solera-domain-security
source_filename: solera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.solera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:30:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-demo.audatex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: solera.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: audatex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solera/security/solera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United States
- Property and Casualty
- Claims
- Claims Technology
- Automotive Claims
- FNOL
- Vehicle Damage Assessment
- Risk Data
- CIECA
- Insurtech
---
