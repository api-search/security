---
api_specs:
- filename: texas-instruments-financial-api-openapi.yml
  format: yaml
  label: Texas Instruments Financial API
  slug: texas-instruments-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-financial-api-openapi.yml
- filename: texas-instruments-orders-api-openapi.yml
  format: yaml
  label: Texas Instruments Orders API
  slug: texas-instruments-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-orders-api-openapi.yml
- filename: texas-instruments-product-information-api-openapi.yml
  format: yaml
  label: Texas Instruments Product Information API
  slug: texas-instruments-product-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-product-information-api-openapi.yml
- filename: texas-instruments-product-information-orchestrated-api-openapi.yml
  format: yaml
  label: Texas Instruments Product Information Orchestrated API
  slug: texas-instruments-product-information-orchestrated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-product-information-orchestrated-api-openapi.yml
- filename: texas-instruments-products-api-openapi.yml
  format: yaml
  label: Texas Instruments Products API
  slug: texas-instruments-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-products-api-openapi.yml
- filename: texas-instruments-shipments-api-openapi.yml
  format: yaml
  label: Texas Instruments Shipments API
  slug: texas-instruments-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texas-instruments/openapi/texas-instruments-shipments-api-openapi.yml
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
  domain: texas-instruments.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ti.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - webex
hosts:
- host: www.texas-instruments.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''www.texas-i'
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.ti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: transact.ti.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Texas Instruments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Texas Instruments, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Texas Instruments
provider_slug: texas-instruments
slug: texas-instruments-domain-security
source_filename: texas-instruments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.texas-instruments.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''www.texas-i'\n  hsts: null\n- host: www.ti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: transact.ti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: texas-instruments.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: ti.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/texas-instruments/security/texas-instruments-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Electronics
- Ordering
- Semiconductors
- Supply Chain
- Fortune 500
---
