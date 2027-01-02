---
api_specs:
- filename: hello-retail-customer-bias-api-openapi.yml
  format: yaml
  label: Hello Retail Customer Bias API
  slug: hello-retail-customer-bias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hello-retail/openapi/hello-retail-customer-bias-api-openapi.yml
- filename: hello-retail-pages-api-openapi.yml
  format: yaml
  label: Hello Retail Pages API
  slug: hello-retail-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hello-retail/openapi/hello-retail-pages-api-openapi.yml
- filename: hello-retail-recommendations-api-openapi.yml
  format: yaml
  label: Hello Retail Recommendations API
  slug: hello-retail-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hello-retail/openapi/hello-retail-recommendations-api-openapi.yml
- filename: hello-retail-search-api-openapi.yml
  format: yaml
  label: Hello Retail Search API
  slug: hello-retail-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hello-retail/openapi/hello-retail-search-api-openapi.yml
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
  domain: helloretail.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 28 06:27:17 2027 GMT
  host: developer.helloretail.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 04:34:00 2027 GMT
  host: www.helloretail.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 14 00:06:16 2027 GMT
  host: core.helloretail.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hello Retail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hello Retail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hello Retail
provider_slug: hello-retail
slug: hello-retail-domain-security
source_filename: hello-retail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.helloretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:27:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: www.helloretail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:34:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: core.helloretail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 00:06:16 2027 GMT\n  hsts: null\ndomains:\n- domain: helloretail.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hello-retail/security/hello-retail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Commerce
- Personalization
- Product Recommendations
- Retail
---
