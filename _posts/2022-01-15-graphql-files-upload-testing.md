---
sitemap: false
canonical_url: https://jetrockets.com/blog/graphql-files-upload-testing
title: GraphQL files upload testing
render_with_liquid: false
date: '2022-01-15'
tags:
- Rails
- Testing
description: Learn effective GraphQL file upload testing methods using apollo-upload-server-ruby,
  enhancing your Rails apps' reliability.
---

Graphql is not very convenient when it comes to uploading files, but it is possible, for example, gem [apollo-upload-server-ruby](https://github.com/jetruby/apollo_upload_server-ruby)  is often used for this purpose.

To check file uploads with [apollo-upload-server-ruby](https://github.com/jetruby/apollo_upload_server-ruby), I recommend using [Altair GraphQL Client](https://altair.sirmuel.design/) it allows you to easily upload files, unlike more well-known competitors such as **insomnia**.

Unit-testing file uploads with [apollo-upload-server-ruby](https://github.com/jetruby/apollo_upload_server-ruby) is not very obvious either, by examining the source code of the [apollo-upload-server-ruby](https://github.com/jetruby/apollo_upload_server-ruby) gem I found that in order for [apollo-upload-server-ruby](https://github.com/jetruby/apollo_upload_server-ruby) to properly respond to an uploaded file, the following code must be used:

```ruby
 RSpec.describe Mutations::YourMutation, type: :mutation do
  subject { YourSchema.execute(query, variables: graphql_variables).as_json }
let(:uploaded_file) { Rack::Test::UploadedFile.new('spec/fixtures/files/test.png') }
let(:graphql_variables) { { image: image } }
  let(:image) do
    ApolloUploadServer::Wrappers::UploadedFile.new(
      ActionDispatch::Http::UploadedFile.new(
        tempfile: uploaded_file, filename: File.basename(uploaded_file),
        type: 'image/png'
      )
    )
  end
  def query
    <<~GRAPHQL
       mutation YourMutation($image: Upload!) {
        images(input: { image: $image }) {
          image {
            id
          }
        }
      }
    GRAPHQL
  end
```

***Happy Testing!***
