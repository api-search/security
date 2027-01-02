---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kafka-connect-connector-plugins-api-openapi.yml
  format: yaml
  label: Kafka Connect Connector Plugins API
  slug: kafka-connect-connector-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-connector-plugins-api-openapi.yml
- filename: kafka-connect-connectors-api-openapi.yml
  format: yaml
  label: Kafka Connect Connectors API
  slug: kafka-connect-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-connectors-api-openapi.yml
- filename: kafka-connect-kafka-connect-rest-api-api-openapi.yml
  format: yaml
  label: Kafka Connect Kafka Connect REST API
  slug: kafka-connect-kafka-connect-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kafka-connect/openapi/kafka-connect-kafka-connect-rest-api-api-openapi.yml
auth_types: []
description: Authentication mechanisms documented for Kafka Connect clients
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Kafka Connect Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kafka Connect declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Kafka Connect
provider_slug: kafka-connect
scheme_count: 5
schemes:
- evidence: Apache Kafka allows clients to use SSL for encryption of traffic as well as authentication.
  how_to_obtain: Generate a keypair and obtain a signed certificate from a trusted CA as described in the SSL setup documentation.
  location: client certificate (TLS handshake)
  name: SSL
  type: mtls
- evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.
  how_to_obtain: Configure a Kerberos principal and keytab as described in the SASL/Kerberos documentation.
  location: JAAS configuration file or sasl.jaas.config property
  name: SASL/GSSAPI (Kerberos)
  type: other
- evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.
  how_to_obtain: Provide username and password in the JAAS config as shown in the PLAIN example.
  location: JAAS configuration file or sasl.jaas.config property
  name: SASL/PLAIN
  type: other
- evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.
  how_to_obtain: Configure SCRAM credentials (username, password) in the JAAS config as shown in the SCRAM example.
  location: JAAS configuration file or sasl.jaas.config property
  name: SASL/SCRAM
  type: other
- evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.
  how_to_obtain: Configure OAUTHBEARER login module with token retrieval as described in the OAUTHBEARER documentation.
  location: JAAS configuration file or sasl.jaas.config property
  name: SASL/OAUTHBEARER
  type: other
slug: kafka-connect-authentication
source_filename: kafka-connect-authentication.yml
source_heading: Authentication Profile
source_url: https://kafka.apache.org/44/security/encryption-and-authentication-using-ssl/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kafka.apache.org/44/security/encryption-and-authentication-using-ssl/\nsources:\n- https://kafka.apache.org/44/security/encryption-and-authentication-using-ssl/\n- https://kafka.apache.org/44/security/authentication-using-sasl/\n- https://kafka.apache.org/44/getting-started/\n- https://kafka.apache.org/quickstart/\ndescription: Authentication mechanisms documented for Kafka Connect clients\nschemes:\n- type: mtls\n  name: SSL\n  evidence: Apache Kafka allows clients to use SSL for encryption of traffic as well as authentication.\n  location: client certificate (TLS handshake)\n  how_to_obtain: Generate a keypair and obtain a signed certificate from a trusted CA as described in the SSL setup documentation.\n- type: other\n  name: SASL/GSSAPI (Kerberos)\n  evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.\n  location: JAAS\
  \ configuration file or sasl.jaas.config property\n  how_to_obtain: Configure a Kerberos principal and keytab as described in the SASL/Kerberos documentation.\n- type: other\n  name: SASL/PLAIN\n  evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.\n  location: JAAS configuration file or sasl.jaas.config property\n  how_to_obtain: Provide username and password in the JAAS config as shown in the PLAIN example.\n- type: other\n  name: SASL/SCRAM\n  evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.\n  location: JAAS configuration file or sasl.jaas.config property\n  how_to_obtain: Configure SCRAM credentials (username, password) in the JAAS config as shown in the SCRAM example.\n- type: other\n  name: SASL/OAUTHBEARER\n  evidence: Kafka uses the Java Authentication and Authorization Service ( JAAS ) for SASL configuration.\n  location: JAAS configuration file or sasl.jaas.config property\n\
  \  how_to_obtain: Configure OAUTHBEARER login module with token retrieval as described in the OAUTHBEARER documentation.\ndocs: https://kafka.apache.org/44/security/encryption-and-authentication-using-ssl/\n"
source_yaml_url: https://artifacts.apis.io/kafka-connect/authentication/kafka-connect-authentication.yml
summary_line: 5 schemes
tags:
- Apache Kafka
- Connectors
- Data Integration
- ETL
- Streaming
---
