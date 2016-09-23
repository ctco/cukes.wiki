Cukes-REST supports external plugins to be added to your QA setup.

First, you have to create a class, that implements "CukesRestPlugin" interface, overriding **Before** and **After** execution stages. This was you can perfectly choose a stage to inject your custom code to.

Example: 

