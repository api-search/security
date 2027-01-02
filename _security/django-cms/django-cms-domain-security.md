---
api_specs:
- filename: django-cms-breadcrumbs-api-openapi.yml
  format: yaml
  label: Django CMS Breadcrumbs API
  slug: django-cms-breadcrumbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-breadcrumbs-api-openapi.yml
- filename: django-cms-health-api-openapi.yml
  format: yaml
  label: Django CMS Health API
  slug: django-cms-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-health-api-openapi.yml
- filename: django-cms-languages-api-openapi.yml
  format: yaml
  label: Django CMS Languages API
  slug: django-cms-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-languages-api-openapi.yml
- filename: django-cms-menus-api-openapi.yml
  format: yaml
  label: Django CMS Menus API
  slug: django-cms-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-menus-api-openapi.yml
- filename: django-cms-pages-api-openapi.yml
  format: yaml
  label: Django CMS Pages API
  slug: django-cms-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-pages-api-openapi.yml
- filename: django-cms-placeholders-api-openapi.yml
  format: yaml
  label: Django CMS Placeholders API
  slug: django-cms-placeholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-placeholders-api-openapi.yml
- filename: django-cms-plugins-api-openapi.yml
  format: yaml
  label: Django CMS Plugins API
  slug: django-cms-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/django-cms/openapi/django-cms-plugins-api-openapi.yml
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
  domain: django-cms.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 07:04:07 2027 GMT
  host: www.django-cms.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: djangocms-rest.readthedocs.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Django CMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Django CMS, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Django CMS
provider_slug: django-cms
slug: django-cms-domain-security
source_filename: django-cms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.django-cms.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:04:07 2027 GMT\n  hsts: false\n- host: djangocms-rest.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: django-cms.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/django-cms/security/django-cms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS
- Content Management
- Django
- Python
- Headless CMS
- REST API
- Open Source
- Pages
- Plugins
- Placeholders
---
