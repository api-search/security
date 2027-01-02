---
api_specs:
- filename: vaheroesph-com-applications-api-openapi.yml
  format: yaml
  label: VA Heroes PH Applications API
  slug: vaheroesph-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-applications-api-openapi.yml
- filename: vaheroesph-com-community-api-openapi.yml
  format: yaml
  label: VA Heroes PH Community API
  slug: vaheroesph-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-community-api-openapi.yml
- filename: vaheroesph-com-contact-api-openapi.yml
  format: yaml
  label: VA Heroes PH Contact API
  slug: vaheroesph-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-contact-api-openapi.yml
- filename: vaheroesph-com-faqs-api-openapi.yml
  format: yaml
  label: VA Heroes PH FAQs API
  slug: vaheroesph-com-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-faqs-api-openapi.yml
- filename: vaheroesph-com-hero-paths-api-openapi.yml
  format: yaml
  label: VA Heroes PH Hero Paths API
  slug: vaheroesph-com-hero-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-hero-paths-api-openapi.yml
- filename: vaheroesph-com-system-api-openapi.yml
  format: yaml
  label: VA Heroes PH System API
  slug: vaheroesph-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaheroesph-com/openapi/vaheroesph-com-system-api-openapi.yml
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
  domain: vaheroesph.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 20:46:44 2027 GMT
  host: vaheroesph.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 22:46:00 2027 GMT
  host: www.vaheroesph.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VA Heroes PH Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VA Heroes PH, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VA Heroes PH
provider_slug: vaheroesph-com
slug: vaheroesph-com-domain-security
source_filename: vaheroesph-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vaheroesph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:46:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.vaheroesph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:46:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vaheroesph.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vaheroesph-com/security/vaheroesph-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Virtual Assistant
- Training
- Philippines
- Remote Work
---
