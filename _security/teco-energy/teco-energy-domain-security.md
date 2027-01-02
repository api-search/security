---
api_specs:
- filename: teco-energy-accounts-api-openapi.yml
  format: yaml
  label: TECO Energy Accounts API
  slug: teco-energy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teco-energy/openapi/teco-energy-accounts-api-openapi.yml
- filename: teco-energy-billing-api-openapi.yml
  format: yaml
  label: TECO Energy Billing API
  slug: teco-energy-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teco-energy/openapi/teco-energy-billing-api-openapi.yml
- filename: teco-energy-energy-usage-api-openapi.yml
  format: yaml
  label: TECO Energy Usage API
  slug: teco-energy-energy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teco-energy/openapi/teco-energy-energy-usage-api-openapi.yml
- filename: teco-energy-outages-api-openapi.yml
  format: yaml
  label: TECO Energy Outages API
  slug: teco-energy-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teco-energy/openapi/teco-energy-outages-api-openapi.yml
- filename: teco-energy-service-requests-api-openapi.yml
  format: yaml
  label: TECO Energy Service Requests API
  slug: teco-energy-service-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teco-energy/openapi/teco-energy-service-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue " pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "geotrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tecoenergy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - docusign
  - miro
- bimi: false
  caa:
  - 0 issue "geotrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tampaelectric.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: www.tecoenergy.com
  hsts: false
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: www.tampaelectric.com
  hsts: false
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
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: account.tecoenergy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TECO Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TECO Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TECO Energy
provider_slug: teco-energy
slug: teco-energy-domain-security
source_filename: teco-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tecoenergy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\n- host: www.tampaelectric.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: account.tecoenergy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tecoenergy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \" pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazonaws.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"geotrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - docusign\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: tampaelectric.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teco-energy/security/teco-energy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Utilities
- Electric
- Natural Gas
- Smart Grid
- Tampa Bay
- Fortune 1000
---
