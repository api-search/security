---
api_specs:
- filename: wordpress-block-types-api-openapi.yml
  format: yaml
  label: WordPress Block Types API
  slug: wordpress-block-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-block-types-api-openapi.yml
- filename: wordpress-blocks-api-openapi.yml
  format: yaml
  label: WordPress Blocks API
  slug: wordpress-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-blocks-api-openapi.yml
- filename: wordpress-categories-api-openapi.yml
  format: yaml
  label: WordPress Categories API
  slug: wordpress-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-categories-api-openapi.yml
- filename: wordpress-comments-api-openapi.yml
  format: yaml
  label: WordPress Comments API
  slug: wordpress-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-comments-api-openapi.yml
- filename: wordpress-media-api-openapi.yml
  format: yaml
  label: WordPress Media API
  slug: wordpress-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-media-api-openapi.yml
- filename: wordpress-pages-api-openapi.yml
  format: yaml
  label: WordPress Pages API
  slug: wordpress-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-pages-api-openapi.yml
- filename: wordpress-plugins-api-openapi.yml
  format: yaml
  label: WordPress Plugins API
  slug: wordpress-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-plugins-api-openapi.yml
- filename: wordpress-post-types-api-openapi.yml
  format: yaml
  label: WordPress Post Types API
  slug: wordpress-post-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-post-types-api-openapi.yml
- filename: wordpress-posts-api-openapi.yml
  format: yaml
  label: WordPress Posts API
  slug: wordpress-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-posts-api-openapi.yml
- filename: wordpress-search-api-openapi.yml
  format: yaml
  label: WordPress Search API
  slug: wordpress-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-search-api-openapi.yml
- filename: wordpress-settings-api-openapi.yml
  format: yaml
  label: WordPress Settings API
  slug: wordpress-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-settings-api-openapi.yml
- filename: wordpress-tags-api-openapi.yml
  format: yaml
  label: WordPress Tags API
  slug: wordpress-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-tags-api-openapi.yml
- filename: wordpress-themes-api-openapi.yml
  format: yaml
  label: WordPress Themes API
  slug: wordpress-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-themes-api-openapi.yml
- filename: wordpress-users-api-openapi.yml
  format: yaml
  label: WordPress Users API
  slug: wordpress-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordpress/openapi/wordpress-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/53691143"
  - 0 iodef "mailto:caa@wordpress.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wordpress.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wp-cli.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 15:35:11 2027 GMT
  host: www.wordpress.org
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 15:35:11 2027 GMT
  host: developer.wordpress.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 19:44:10 2027 GMT
  host: wp-cli.org
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WordPress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WordPress, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WordPress
provider_slug: wordpress
slug: wordpress-domain-security
source_filename: wordpress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wordpress.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:35:11 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: developer.wordpress.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:35:11 2027 GMT\n  hsts: false\n- host: wp-cli.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:44:10 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\ndomains:\n- domain: wordpress.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/53691143\"\n  - 0 iodef \"mailto:caa@wordpress.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wp-cli.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordpress/security/wordpress-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS
- Content Management
- Open Source
- WordPress
---
