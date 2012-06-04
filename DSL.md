### example

This is just RSpec's built in example method, we hook into the metadata surrounding it. `it` could also be used.

This test describes an `Orders` resource that supports the HTTP POST verb. The test defines a `name` parameter. There is one example, which creates an Order with the name parameter bound to "My Order." When this example is run, the document `orders/creating_an_order.html` will be generated.

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }

  post "/orders" do
    example "Creating an order" do
      do_request
      # make assertions on last_response
    end
  end
end
```

### example_request

The same as example, except it does the request as the first step. Only assertions are required in the block. You can also pass it a hash to be sent to do_request.

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }

  post "/orders" do
    example_request "Creating an order", :name => "Other name" do
      # make assertions on last_response
    end
  end
end
```

## Example Group Methods

### resource

Create a set of documentation examples that go together. Acts as a describe block.

```ruby
resource "Orders" do
end
```

### get, post, put, delete

The method that will be sent along with the url. The following example will create a post to `/orders`.

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }

  post "/orders" do
  end
end
```

### parameter

List a parameter on the outputted documentation. Also will send a `let()` variable via post if the name matches. In the following example the post data would be: 

`{ :name => "My Order" }`

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }
end
```

### required_parameters

This lists parameters on the outputted documentation as required.

```ruby
resource "Orders" do
  parameter :id
  required_parameters :id
end
```

### scope_parameters

This scopes parameters that are sent underneath a key. In the following example the post data would be: 

`{ :order => { :name => "My Order" } }`

```ruby
resource "Orders" do
  parameter :name
  scope_parameters :order, [:name]

  let(:name) { "My Order" }
end
```

### callback

### trigger_callback

## Example methods

### callback_url

### do_callback

### do_request

Sends the request to the app.

### last_response

The last response from the app.

### params

Get a hash of parameters that will be sent. In the following example the params hash would be: 

`{ :name => "My Order" }`

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }
end
```

### query_string

Data that will be sent as a query string instead of post data. Used in GET requests. In the following example the request will be `GET /orders?name=My+Order`.

```ruby
resource "Orders" do
  parameter :name

  let(:name) { "My Order" }

  get "/orders" do
  end
end
```