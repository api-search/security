---
api_specs:
- filename: open-government-new-south-wales-browse-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Browse API
  slug: open-government-new-south-wales-browse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-browse-api-openapi.yml
- filename: open-government-new-south-wales-details-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Details API
  slug: open-government-new-south-wales-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-details-api-openapi.yml
- filename: open-government-new-south-wales-fuelcheckrefdata-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Fuel Check Ref Data API
  slug: open-government-new-south-wales-fuelcheckrefdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-fuelcheckrefdata-api-openapi.yml
- filename: open-government-new-south-wales-fuelpricecheck-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Fuel Price Check API
  slug: open-government-new-south-wales-fuelpricecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-fuelpricecheck-api-openapi.yml
- filename: open-government-new-south-wales-pharmacyregister-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Pharmacyregister API
  slug: open-government-new-south-wales-pharmacyregister-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-pharmacyregister-api-openapi.yml
- filename: open-government-new-south-wales-security-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Security API
  slug: open-government-new-south-wales-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-security-api-openapi.yml
- filename: open-government-new-south-wales-verify-api-openapi.yml
  format: yaml
  label: Open Government, New South Wales Verify API
  slug: open-government-new-south-wales-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-government-new-south-wales/openapi/open-government-new-south-wales-verify-api-openapi.yml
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
  domain: nsw.gov.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Feb  2 05:19:01 2027 GMT
  host: api.nsw.gov.au
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 04:47:12 2027 GMT
  host: api.onegov.nsw.gov.au
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Government, New South Wales Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Government, New South Wales, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Open Government, New South Wales
provider_slug: open-government-new-south-wales
slug: open-government-new-south-wales-domain-security
source_filename: open-government-new-south-wales-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.nsw.gov.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:19:01 2027 GMT\n  hsts: false\n- host: api.onegov.nsw.gov.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 04:47:12 2027 GMT\n  hsts: null\ndomains:\n- domain: nsw.gov.au\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-government-new-south-wales/security/open-government-new-south-wales-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Government
- Public APIs
- Open Data
- Australia
- New South Wales
- Public Sector
- Fuel Prices
---
