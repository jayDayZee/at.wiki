### Code running within graphNodes

In general, code within graphNodes has access only to two dictionaries
* the "context", which is the dictionary in the graphNode that the traveller is currently traversing
* the "traveller", which is the traveller's own dictionary

In order to be useful, code within the graphNode's also needs to have access to:
* persistence mechanism
* creating new nodes
* application configuration

#### Persistence Mechanism
* graphNodes have indirect access to the persistence mechanism
  * during the preamble, before the `codeBlock` is `eval`uated, data is read from or written to the database if * a request is placed in `traveller.atStore.ARBITRARY_IDENTIFIER`
  * the results are filed in `traveller.results.atStore.ARBITRARY_IDENTIFIER`
>In general, the `traveller.results` namespace is writable and can be read by any code. data should always be copied out of `traveller.results` during the `codeBlock` if it is to have a contextualised meaning

#### Creating new Nodes
* a graphNode can potentially be an empty dictionary, so there is no limitation on the creation of them in memory, however, new nodes cannot be created with the same ID as existing nodes. Because the graphNodes do not have direct access to the persistence mechanism, there is no manner for code to alter existing node definitions from beneath the application layer.

#### Application Configuration
* `codeBlock` code in graphNodes has access to `atApplication.configuration` read only through the use of the getConfiguration function