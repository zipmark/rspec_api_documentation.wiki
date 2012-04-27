# Changes

## 0.5.0
* JSON keys in a request changed:
  * method -> request_method
  * route -> request_path
* TestClient became RackTestClient in removing Rack::Test
* last_response was hidden, use one of the following methods to access requests/responses
  * response_headers
  * status
  * response_body
  * request_method
  * request_headers
  * request_body