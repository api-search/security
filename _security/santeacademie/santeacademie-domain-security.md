---
api_specs:
- filename: santeacademie-article-api-openapi.yml
  format: yaml
  label: Santé Académie Article API
  slug: santeacademie-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-article-api-openapi.yml
- filename: santeacademie-customcatalog-api-openapi.yml
  format: yaml
  label: Santé Académie Custom Catalog API
  slug: santeacademie-customcatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-customcatalog-api-openapi.yml
- filename: santeacademie-faq-api-openapi.yml
  format: yaml
  label: Santé Académie Faq API
  slug: santeacademie-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-faq-api-openapi.yml
- filename: santeacademie-health-facility-api-openapi.yml
  format: yaml
  label: Santé Académie Health Facility API
  slug: santeacademie-health-facility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-health-facility-api-openapi.yml
- filename: santeacademie-job-api-openapi.yml
  format: yaml
  label: Santé Académie Job API
  slug: santeacademie-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-job-api-openapi.yml
- filename: santeacademie-jobspace-api-openapi.yml
  format: yaml
  label: Santé Académie Job Space API
  slug: santeacademie-jobspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-jobspace-api-openapi.yml
- filename: santeacademie-mediacategory-api-openapi.yml
  format: yaml
  label: Santé Académie Media Category API
  slug: santeacademie-mediacategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-mediacategory-api-openapi.yml
- filename: santeacademie-pharmacy-api-openapi.yml
  format: yaml
  label: Santé Académie Pharmacy API
  slug: santeacademie-pharmacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-pharmacy-api-openapi.yml
- filename: santeacademie-resource-api-openapi.yml
  format: yaml
  label: Santé Académie Resource API
  slug: santeacademie-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-resource-api-openapi.yml
- filename: santeacademie-sitemap-api-openapi.yml
  format: yaml
  label: Santé Académie Sitemap API
  slug: santeacademie-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-sitemap-api-openapi.yml
- filename: santeacademie-testimonial-api-openapi.yml
  format: yaml
  label: Santé Académie Testimonial API
  slug: santeacademie-testimonial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-testimonial-api-openapi.yml
- filename: santeacademie-topic-api-openapi.yml
  format: yaml
  label: Santé Académie Topic API
  slug: santeacademie-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santeacademie/openapi/santeacademie-topic-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: santeacademie.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.santeacademie.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 11 02:29:51 2027 GMT
  host: frontstage.santeacademie.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Santé Académie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Santé Académie, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Santé Académie
provider_slug: santeacademie
slug: santeacademie-domain-security
source_filename: santeacademie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.santeacademie.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\n- host: frontstage.santeacademie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 02:29:51 2027 GMT\n  hsts: false\ndomains:\n- domain: santeacademie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/santeacademie/security/santeacademie-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- EdTech
- Healthcare Training
- Continuing Education
- DPC
- E-Learning
- France
- Healthcare Professionals
- Course Catalog
- LMS
---
