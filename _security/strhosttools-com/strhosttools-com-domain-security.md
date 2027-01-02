---
api_specs:
- filename: strhosttools-com-airbnb-host-only-api-openapi.yml
  format: yaml
  label: STR Host Tools Airbnb Host Only API
  slug: strhosttools-com-airbnb-host-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-airbnb-host-only-api-openapi.yml
- filename: strhosttools-com-checkout-check-api-openapi.yml
  format: yaml
  label: STR Host Tools Checkout Check API
  slug: strhosttools-com-checkout-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-checkout-check-api-openapi.yml
- filename: strhosttools-com-claim-deadlines-api-openapi.yml
  format: yaml
  label: STR Host Tools Claim Deadlines API
  slug: strhosttools-com-claim-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-claim-deadlines-api-openapi.yml
- filename: strhosttools-com-lead-window-api-openapi.yml
  format: yaml
  label: STR Host Tools Lead Window API
  slug: strhosttools-com-lead-window-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-lead-window-api-openapi.yml
- filename: strhosttools-com-price-match-api-openapi.yml
  format: yaml
  label: STR Host Tools Price Match API
  slug: strhosttools-com-price-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-price-match-api-openapi.yml
- filename: strhosttools-com-vrbo-reprice-api-openapi.yml
  format: yaml
  label: STR Host Tools Vrbo Reprice API
  slug: strhosttools-com-vrbo-reprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-vrbo-reprice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: strhosttools.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 16:41:34 2027 GMT
  host: strhosttools.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: STR Host Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for STR Host Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: STR Host Tools
provider_slug: strhosttools-com
slug: strhosttools-com-domain-security
source_filename: strhosttools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strhosttools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:41:34 2027 GMT\n  hsts: false\ndomains:\n- domain: strhosttools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strhosttools-com/security/strhosttools-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Short-Term Rental
- Tools
- Calculators
- Airbnb
- Vrbo
---
