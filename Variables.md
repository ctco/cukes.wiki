## Variables

#### Setting and Reading a value
    Given let variable "gadgetId" equal to "12345"
    When the client performs GET request on /gadgets/{(gadgetId)}

#### Copying a value from Response HTTP header
    Given request body from file gadgets/requests/newGadget.json
    When the client performs POST request on /gadgets
    Then let variable "gadgetURL" equal to header "Location" value

#### Copying a value from property from Response body
    Given request body from file gadgets/requests/newGadget.json
    When the client performs POST request on /gadgets
    Then let variable "gadgetOwner" equal to property "owner" value