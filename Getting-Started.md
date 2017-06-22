## Integrating Docet into an Existing Application
Integrating Docet into an existing application is a process involving two layers of your application's architecture: the _server side_ and the _client side_.

First things first, _integration occurs on the client side_, in other words, in the layer running on the Web browser. This activity simply comes down to include a small javascript library and a base css into a Web page: the library takes care of shaping and issuing requests for pages, parsing responses and showing the corresponding content along with table of contents and navigation bars. The provided css allows for a base theme and layout which, in any way, can be customized accordinlgly to the look-and-feel of your application.

On the _server side_ is it necessary to include the actual _Docet engine_ so than request for documentation pages coming to your backend can be forwarded to the engine which - via a locator service - will find the requested page, pre-process it (so as to correctly rendering links and others interactive content) and return the page ready to the client ready to be shown on the Web browser.

In the following sections, a step-by-step guide on how integrating Docet into your existing Java-based applications is provided: the  code snipped adopted are taken from the sample application example included in the code under the `docet-sample-app` folder.

### On the Browser Side

### On the Server Side