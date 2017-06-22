## Integrating Docet into an Existing Application
Integrating Docet into an existing application is a process involving two layers of your application's architecture: the _server side_ and the _client side_.

First things first, _integration occurs on the client side_, in other words, in the layer running on the Web browser. This activity simply comes down to include a small javascript library and a base css into a Web page: the library takes care of shaping and issuing requests for pages, parsing responses and showing the corresponding content along with table of contents and navigation bars. The provided css allows for a base theme and layout which, in any way, can be customized accordinlgly to the look-and-feel of your application.

On the _server side_ is it necessary to include the actual _Docet engine_ so than request for documentation pages coming to your backend can be forwarded to the engine which - via a locator service - will find the requested page, pre-process it (so as to correctly rendering links and others interactive content) and return the page ready to the client ready to be shown on the Web browser.

In the following sections, a step-by-step guide on how integrating Docet into your existing Java-based applications is provided: the  code snipped adopted are taken from the sample application example included in the code under the `docet-sample-app` folder.

### Requirements
In order to work Docet simply requires jQuery 1.x and Java 8. 

### On the Browser Side
Docet has been conceived as a single-page application: the simplest way to include it in your application is to define a Web page including the necessary javascript and css files, such as in the following sample code snippet:
```
<html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <script src="js/jquery.min.js" type="text/javascript"></script>
        <link href="docetres/docet/docet.css" type="text/css" rel="stylesheet" />
        <script src="docetres/docet/docet.js" type="text/javascript"></script>
    </head>
    <body>
        ...
    </body>
</html>
```

### On the Server Side