---
api_specs:
- filename: agilent-technologies-cores-api-openapi.yml
  format: yaml
  label: agilent-technologies Cores API
  slug: agilent-technologies-cores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-cores-api-openapi.yml
- filename: agilent-technologies-invoices-api-openapi.yml
  format: yaml
  label: agilent-technologies Invoices API
  slug: agilent-technologies-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-invoices-api-openapi.yml
- filename: agilent-technologies-members-api-openapi.yml
  format: yaml
  label: agilent-technologies Members API
  slug: agilent-technologies-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-members-api-openapi.yml
- filename: agilent-technologies-projects-api-openapi.yml
  format: yaml
  label: agilent-technologies Projects API
  slug: agilent-technologies-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-projects-api-openapi.yml
- filename: agilent-technologies-reservations-api-openapi.yml
  format: yaml
  label: agilent-technologies Reservations API
  slug: agilent-technologies-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-reservations-api-openapi.yml
- filename: agilent-technologies-service-requests-api-openapi.yml
  format: yaml
  label: agilent-technologies Service Requests API
  slug: agilent-technologies-service-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-service-requests-api-openapi.yml
- filename: agilent-technologies-services-api-openapi.yml
  format: yaml
  label: agilent-technologies Services API
  slug: agilent-technologies-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agilent-technologies/openapi/agilent-technologies-services-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agilent.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - webex
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.agilent.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: slims-python-api.readthedocs.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun  3 00:41:03 2027 GMT
  host: crosslab-api.agilent.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agilent Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agilent Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agilent Technologies
provider_slug: agilent-technologies
slug: agilent-technologies-domain-security
source_filename: agilent-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agilent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: null\n- host: slims-python-api.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: crosslab-api.agilent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  3 00:41:03 2027 GMT\n  hsts: false\ndomains:\n- domain: agilent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agilent-technologies/security/agilent-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Life Sciences
- Diagnostics
- Laboratory
- Scientific Instruments
- LIMS
- Laboratory Automation
---
