## bedore-sanic-openapi

ref. https://github.com/channelcat/sanic-openapi/

You can write documents of sanic-based api server with the follwing elements.
- doc
  - To describe a document about 'method'.
  - Add '@doc' decorator to the method.
- model
  - To define a 'model' class.
  - Combine 'doc.Type' instance with the class.

You can view your documents at 'localhost:port/swagger/'.