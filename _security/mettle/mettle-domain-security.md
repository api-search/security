---
api_specs:
- filename: mettle-atm-api-openapi.yml
  format: yaml
  label: Mettle ATM API
  slug: mettle-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-atm-api-openapi.yml
- filename: mettle-bca-api-openapi.yml
  format: yaml
  label: Mettle BCA API
  slug: mettle-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-bca-api-openapi.yml
- filename: mettle-branch-api-openapi.yml
  format: yaml
  label: Mettle Branch API
  slug: mettle-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-branch-api-openapi.yml
- filename: mettle-ccc-api-openapi.yml
  format: yaml
  label: Mettle CCC API
  slug: mettle-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-ccc-api-openapi.yml
- filename: mettle-pca-api-openapi.yml
  format: yaml
  label: Mettle PCA API
  slug: mettle-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-pca-api-openapi.yml
- filename: mettle-sme-api-openapi.yml
  format: yaml
  label: Mettle SME API
  slug: mettle-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mettle/openapi/mettle-sme-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mettle.co.uk
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - miro
  - slack
  - twilio
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:RBS.Group.PKI.Certificates@rbs.co.uk"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: bankofapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.mettle.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.bankofapis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.openbanking.prd-mettle.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mettle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mettle, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mettle
provider_slug: mettle
slug: mettle-domain-security
source_filename: mettle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mettle.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.bankofapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.openbanking.prd-mettle.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: mettle.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bankofapis.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:RBS.Group.PKI.Certificates@rbs.co.uk\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mettle/security/mettle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Banking
- Business Banking
- Open Banking
- PSD2
- OBIE
- FAPI
- United Kingdom
- Payments
- Account Information
- Challenger Bank
- Fintech
---
