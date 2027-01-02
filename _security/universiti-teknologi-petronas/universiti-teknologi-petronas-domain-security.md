---
api_specs:
- filename: universiti-teknologi-petronas-discovery-api-openapi.yml
  format: yaml
  label: Universiti Teknologi PETRONAS Discovery API
  slug: universiti-teknologi-petronas-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universiti-teknologi-petronas/openapi/universiti-teknologi-petronas-discovery-api-openapi.yml
- filename: universiti-teknologi-petronas-eprints-rest-api-openapi.yml
  format: yaml
  label: Universiti Teknologi PETRONAS EPrints REST API
  slug: universiti-teknologi-petronas-eprints-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universiti-teknologi-petronas/openapi/universiti-teknologi-petronas-eprints-rest-api-openapi.yml
- filename: universiti-teknologi-petronas-export-api-openapi.yml
  format: yaml
  label: Universiti Teknologi PETRONAS Export API
  slug: universiti-teknologi-petronas-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universiti-teknologi-petronas/openapi/universiti-teknologi-petronas-export-api-openapi.yml
- filename: universiti-teknologi-petronas-oai-pmh-api-openapi.yml
  format: yaml
  label: Universiti Teknologi PETRONAS OAI PMH API
  slug: universiti-teknologi-petronas-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/universiti-teknologi-petronas/openapi/universiti-teknologi-petronas-oai-pmh-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: utp.edu.my
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "entrust.net"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:domains@microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoftonline.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 14:56:47 2027 GMT
  host: www.utp.edu.my
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: ucs.utp.edu.my
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''ucs.utp.edu'
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: login.microsoftonline.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universiti Teknologi PETRONAS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universiti Teknologi PETRONAS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Universiti Teknologi PETRONAS
provider_slug: universiti-teknologi-petronas
slug: universiti-teknologi-petronas-domain-security
source_filename: universiti-teknologi-petronas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.utp.edu.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:56:47 2027 GMT\n  hsts: false\n- host: ucs.utp.edu.my\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''ucs.utp.edu'\n  hsts: null\n- host: login.microsoftonline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: utp.edu.my\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: microsoftonline.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:domains@microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/universiti-teknologi-petronas/security/universiti-teknologi-petronas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Malaysia
- Private Research University
- Research
- Research Repository
- Institutional Repository
- Open Access
- OAI-PMH
- EPrints
- Identity Federation
- LMS
- Scholarly Publishing
---
