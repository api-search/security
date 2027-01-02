---
api_specs:
- filename: sam.gov-cities-api-openapi.yml
  format: yaml
  label: SAM.gov Cities API
  slug: sam.gov-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sam.gov/openapi/sam.gov-cities-api-openapi.yml
- filename: sam.gov-states-api-openapi.yml
  format: yaml
  label: SAM.gov States API
  slug: sam.gov-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sam.gov/openapi/sam.gov-states-api-openapi.yml
- filename: sam.gov-zip-codes-api-openapi.yml
  format: yaml
  label: SAM.gov ZIP Codes API
  slug: sam.gov-zip-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sam.gov/openapi/sam.gov-zip-codes-api-openapi.yml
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
  domain: sam.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "entrust.net"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:hostmaster@gsa.gov"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: gsa.gov
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - webex
hosts:
- cert_expires: May 28 01:04:10 2027 GMT
  host: sam.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:21:20 2027 GMT
  host: open.gsa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 01:03:39 2027 GMT
  host: api.sam.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SAM.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAM.gov, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SAM.gov
provider_slug: sam.gov
slug: sam.gov-domain-security
source_filename: sam.gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sam.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 01:04:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open.gsa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sam.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 01:03:39 2027 GMT\n  hsts: null\ndomains:\n- domain: sam.gov\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gsa.gov\n  dnssec: true\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"entrust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:hostmaster@gsa.gov\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - webex\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sam.gov/security/sam.gov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Procurement
- Contracts
- Entity Management
- Location Services
- GSA
---
