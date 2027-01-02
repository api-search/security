---
api_specs:
- filename: staples-account-api-openapi.yml
  format: yaml
  label: Staples Account API
  slug: staples-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staples/openapi/staples-account-api-openapi.yml
- filename: staples-catalog-api-openapi.yml
  format: yaml
  label: Staples Catalog API
  slug: staples-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staples/openapi/staples-catalog-api-openapi.yml
- filename: staples-delivery-api-openapi.yml
  format: yaml
  label: Staples Delivery API
  slug: staples-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staples/openapi/staples-delivery-api-openapi.yml
- filename: staples-invoices-api-openapi.yml
  format: yaml
  label: Staples Invoices API
  slug: staples-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staples/openapi/staples-invoices-api-openapi.yml
- filename: staples-orders-api-openapi.yml
  format: yaml
  label: Staples Orders API
  slug: staples-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staples/openapi/staples-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:ecams@staples.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: staples.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - twilio
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:ecams@staples.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: staplesadvantage.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.staples.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: www.staplesadvantage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.staplesadvantage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.staples'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Staples Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Staples, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Staples
provider_slug: staples
slug: staples-domain-security
source_filename: staples-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.staples.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: false\n- host: www.staplesadvantage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: null\n- host: api.staplesadvantage.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.staples'\n  hsts: null\ndomains:\n- domain: staples.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:ecams@staples.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n\
  \  - globalsign\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: staplesadvantage.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:ecams@staples.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staples/security/staples-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Office Supplies
- Retail
- Procurement
- B2B
- eProcurement
- Fortune 500
---
