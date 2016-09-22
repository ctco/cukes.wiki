## Configuration

There are standard Cukes-REST configuration items, that are usually stored in "**cukes.properties**" file.
Some properties are mandatory, but not necessarily have to present in the config file, since they have their default values assigned.


### Common properties
Property | Default value | Description
------------ | ------------- | -------------
auth_type                         | VALUE | Description
base_uri                          | VALUE | Description
password                          | VALUE | Description
plugins                           | VALUE | Description
proxy                             | VALUE | Description
relaxed_https                     | VALUE | Description
resources_root                    | VALUE | Description
url_encoding_enabled              | VALUE | Description
username                          | VALUE | Description

### LoadRunner related properties
Property | Default value | Description
------------ | ------------- | -------------
assertions_disabled               | false | Disables all Then steps and skips assertions in Scenarios
context_inflating_enabled         | true  | Applies config properties to the Global context
loadrunner_filter_blocks_requests | false | Caches response HTTP headers and mocks with fake response body