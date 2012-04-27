# Changes

## 0.5.1
* Bug fixes around requiring dependencies

## 0.5.0
* Remove Rack::Test hard dependency
* JSON keys in a request changed:
  * method -> request_method
  * route -> request_path
* TestClient became RackTestClient in removing Rack::Test
* OAuth2MACClient added, currently only supports client credentials
* last_response was hidden, use one of the following methods to access requests/responses
  * response_headers
  * status
  * response_body
  * request_method
  * request_headers
  * request_body