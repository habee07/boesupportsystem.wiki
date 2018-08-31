
"1.5.1.1 Client Widgets 

The client widgets are the user interface elements that are shown in the browser. These widgets are a combination of HTML and JavaScript, the native execution environment for browsers. Vaadin makes extensive use of GWT - Google Widget Toolkit, while GWT is an open source set of tools that allows web developers to create complex JavaScript applications in Java. With Vaadin you can also create your widgets using HTML, JavaScript and CSS directly. The client widgets compose the user interface in a regular Vaadin application and usually each widget has a server counterpart that keeps the user interaction always server side, preventing data loss. 

1.5.1.2 Web Server Layer

 This layer is a Java servlet or a portlet that is in charge of intercept the requests of the widgets and send a response to update the UI. Moreover, it can make asynchronous calls to the widgets like server push calls to update the UI without user interaction. 

Java Servlet

 A Java servlet is a Java program that runs within a Web server. Servlets usually use the Request-response message exchange pattern defined by the HyperText Transfer Protocol. Servlets are also capable of make asynchronous server push on any time required.

 Portlets 

Portlets are pluggable user interface software components. A portlet UI is just like a regular Vaadin application, and is used like pieces of a web page with complete and concise functionality. Like a weather gadget that has a well known function, porlets are commonly used in enterprise portals like Liferay. 

1.5.1.3 Persistence Layer

 The persistence layer is in charge of the data in the application. This layer usually has an interface with a database or an inmemory datasets or a library to store data in the file-system or whatever persistence method you have. If your application needs "

Our architecture is based on vaadin, a 3 tiered/layered architectural style that uses a central repository and client server interface.The Reference above is from "Vaadin Programming Cookbook" is the exact architecture we are using where The:

 Client Widget is the java program using vaadin framework, this allows us to only have server side dependent processing and the client is just a web browser login that displays the information.
Web Server Layer is the tomcat apache server hosting our java program. 
Persistence Layer is the MySQL software running on the server that links up to the web server layer.

![](http://masters.donntu.org/2013/fknt/riabinin/library/img/article8_pic1.png)