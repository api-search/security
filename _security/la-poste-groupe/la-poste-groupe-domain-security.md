---
api_specs:
- filename: la-poste-groupe-administration-api-openapi.yml
  format: yaml
  label: La Poste Groupe Administration API
  slug: la-poste-groupe-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-administration-api-openapi.yml
- filename: la-poste-groupe-applications-api-openapi.yml
  format: yaml
  label: La Poste Groupe Applications API
  slug: la-poste-groupe-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-applications-api-openapi.yml
- filename: la-poste-groupe-digiposte-api-openapi.yml
  format: yaml
  label: La Poste Groupe Digiposte API
  slug: la-poste-groupe-digiposte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-digiposte-api-openapi.yml
- filename: la-poste-groupe-jdd-ditable-api-openapi.yml
  format: yaml
  label: La Poste Groupe JDD / Éditable API
  slug: la-poste-groupe-jdd-ditable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-jdd-ditable-api-openapi.yml
- filename: la-poste-groupe-jdd-donn-es-api-openapi.yml
  format: yaml
  label: La Poste Groupe JDD / Données API
  slug: la-poste-groupe-jdd-donn-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-jdd-donn-es-api-openapi.yml
- filename: la-poste-groupe-jdd-m-tadonn-es-api-openapi.yml
  format: yaml
  label: La Poste Groupe JDD / Métadonnées API
  slug: la-poste-groupe-jdd-m-tadonn-es-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-jdd-m-tadonn-es-api-openapi.yml
- filename: la-poste-groupe-jeux-de-donn-es-jdd-api-openapi.yml
  format: yaml
  label: La Poste Groupe Jeux de données (JDD) API
  slug: la-poste-groupe-jeux-de-donn-es-jdd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-jeux-de-donn-es-jdd-api-openapi.yml
- filename: la-poste-groupe-lh-pro-resources-api-openapi.yml
  format: yaml
  label: La Poste Groupe LH PRO resources API
  slug: la-poste-groupe-lh-pro-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-lh-pro-resources-api-openapi.yml
- filename: la-poste-groupe-partner-api-openapi.yml
  format: yaml
  label: La Poste Groupe Partner API
  slug: la-poste-groupe-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-partner-api-openapi.yml
- filename: la-poste-groupe-resend-purl-api-openapi.yml
  format: yaml
  label: La Poste Groupe Resend Purl API
  slug: la-poste-groupe-resend-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-resend-purl-api-openapi.yml
- filename: la-poste-groupe-suivi-api-openapi.yml
  format: yaml
  label: La Poste Groupe Suivi API
  slug: la-poste-groupe-suivi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-suivi-api-openapi.yml
- filename: la-poste-groupe-user-api-openapi.yml
  format: yaml
  label: La Poste Groupe User API
  slug: la-poste-groupe-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-poste-groupe/openapi/la-poste-groupe-user-api-openapi.yml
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
  domain: lapostegroupe.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: laposte.fr
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: May 27 09:31:21 2027 GMT
  host: www.lapostegroupe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 15:39:33 2027 GMT
  host: developer.laposte.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 15:39:33 2027 GMT
  host: api.laposte.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: La Poste Groupe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for La Poste Groupe, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: La Poste Groupe
provider_slug: la-poste-groupe
slug: la-poste-groupe-domain-security
source_filename: la-poste-groupe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lapostegroupe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 09:31:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.laposte.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 15:39:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.laposte.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 15:39:33 2027 GMT\n  hsts: null\ndomains:\n- domain: lapostegroupe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: laposte.fr\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/la-poste-groupe/security/la-poste-groupe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Shipping
- Package Tracking
- Postal
- Addresses
- Geocoding
- Open Data
- Document Management
- Identity
- Government
- France
---
