---
api_specs:
- filename: iit-kanpur-article-requests-api-openapi.yml
  format: yaml
  label: IIT Kanpur PKK Library Koha REST API
  slug: iit-kanpur-koha-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-article-requests-api-openapi.yml
- filename: iit-kanpur-oai-pmh-api-openapi.yml
  format: yaml
  label: IIT Kanpur PKK Library OAI-PMH API
  slug: iit-kanpur-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-oai-pmh-api-openapi.yml
- filename: iit-kanpur-oauth-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kanpur OAUTH API
  slug: iit-kanpur-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-oauth-api-openapi.yml
- filename: iit-kanpur-2-fa-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kanpur 2 FA API
  slug: iit-kanpur-2-fa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-2-fa-api-openapi.yml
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
  domain: iitk.ac.in
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ror.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: www.iitk.ac.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: libserv.iitk.ac.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
- cert_expires: Mar  5 22:53:57 2027 GMT
  host: ror.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Indian Institute of Technology Kanpur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indian Institute of Technology Kanpur, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Indian Institute of Technology Kanpur
provider_slug: iit-kanpur
slug: iit-kanpur-domain-security
source_filename: iit-kanpur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iitk.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: libserv.iitk.ac.in\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\n- host: ror.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 22:53:57 2027 GMT\n  hsts: null\ndomains:\n- domain: iitk.ac.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: ror.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iit-kanpur/security/iit-kanpur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Institute of Technology
- India
- Research
- Library
- Library Catalog
- Metadata
- Open Access
- OAI-PMH
- Koha
---
