---
api_specs:
- filename: us-patent-and-trademark-office-bulk-datasets-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office Bulk Datasets API
  slug: us-patent-and-trademark-office-bulk-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-bulk-datasets-api-openapi.yml
- filename: us-patent-and-trademark-office-case-documents-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office Case Documents API
  slug: us-patent-and-trademark-office-case-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-case-documents-api-openapi.yml
- filename: us-patent-and-trademark-office-case-status-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office Case Status API
  slug: us-patent-and-trademark-office-case-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-case-status-api-openapi.yml
- filename: us-patent-and-trademark-office-patent-search-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office Patent Search API
  slug: us-patent-and-trademark-office-patent-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-patent-search-api-openapi.yml
- filename: us-patent-and-trademark-office-petition-decisions-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office Petition Decisions API
  slug: us-patent-and-trademark-office-petition-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-petition-decisions-api-openapi.yml
- filename: us-patent-and-trademark-office-ptab-appeals-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office PTAB Appeals API
  slug: us-patent-and-trademark-office-ptab-appeals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-ptab-appeals-api-openapi.yml
- filename: us-patent-and-trademark-office-ptab-interferences-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office PTAB Interferences API
  slug: us-patent-and-trademark-office-ptab-interferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-ptab-interferences-api-openapi.yml
- filename: us-patent-and-trademark-office-ptab-trials-decisions-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office PTAB Trials Decisions API
  slug: us-patent-and-trademark-office-ptab-trials-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-ptab-trials-decisions-api-openapi.yml
- filename: us-patent-and-trademark-office-ptab-trials-documents-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office PTAB Trials Documents API
  slug: us-patent-and-trademark-office-ptab-trials-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-ptab-trials-documents-api-openapi.yml
- filename: us-patent-and-trademark-office-ptab-trials-proceedings-api-openapi.yml
  format: yaml
  label: US Patent and Trademark Office PTAB Trials Proceedings API
  slug: us-patent-and-trademark-office-ptab-trials-proceedings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-patent-and-trademark-office/openapi/us-patent-and-trademark-office-ptab-trials-proceedings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uspto.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - facebook
  - google
  - microsoft
  - webex
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: data.uspto.gov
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
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.uspto.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: tsdrapi.uspto.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US Patent and Trademark Office Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Patent and Trademark Office, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Patent and Trademark Office
provider_slug: us-patent-and-trademark-office
slug: us-patent-and-trademark-office-domain-security
source_filename: us-patent-and-trademark-office-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.uspto.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.uspto.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\n- host: tsdrapi.uspto.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: uspto.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n \
  \ - adobe\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-patent-and-trademark-office/security/us-patent-and-trademark-office-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Patents
- Trademarks
- Intellectual Property
- Open Data
---
