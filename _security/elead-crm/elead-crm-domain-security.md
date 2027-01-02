---
api_specs:
- filename: elead-crm-activities-api-openapi.yml
  format: yaml
  label: Elead Activities API
  slug: elead-crm-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elead-crm/openapi/elead-crm-activities-api-openapi.yml
- filename: elead-crm-customers-api-openapi.yml
  format: yaml
  label: Elead Customers API
  slug: elead-crm-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elead-crm/openapi/elead-crm-customers-api-openapi.yml
- filename: elead-crm-opportunities-api-openapi.yml
  format: yaml
  label: Elead Opportunities API
  slug: elead-crm-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elead-crm/openapi/elead-crm-opportunities-api-openapi.yml
- filename: elead-crm-reference-data-api-openapi.yml
  format: yaml
  label: Elead Reference Data API
  slug: elead-crm-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elead-crm/openapi/elead-crm-reference-data-api-openapi.yml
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
  domain: eleadcrm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fortellis.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.eleadcrm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 06:33:33 2027 GMT
  host: apidocs.fortellis.io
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
- cert_expires: May 28 23:59:59 2027 GMT
  host: api.fortellis.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Elead Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elead, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Elead
provider_slug: elead-crm
slug: elead-crm-domain-security
source_filename: elead-crm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eleadcrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\n- host: apidocs.fortellis.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 06:33:33 2027 GMT\n  hsts: false\n- host: api.fortellis.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: eleadcrm.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: fortellis.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elead-crm/security/elead-crm-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- CRM
- Automotive
- Dealership
- Sales
- Leads
- Fortellis
- CDK Global
---
