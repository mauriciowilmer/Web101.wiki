Day 1:Introduction to Web Servers (Start March 8-19 MWF , Class Start 9:00AM onwards)

->Working of Internet
        : Harware communication devices and software communication protocols
        are required for communication across the Internet, the application
        software provides useful functionalities.
->Client-Server Interaction : In a Network application, two application programs participate in
        and coommunication: one application iniates communication and the Other
        accept it.
        :this is the methodology used for internet communication.
->Client-Server : are two application involved in communication.
        : Involves the Client requesting serve from server.
        : The Server provides the requestd service.
->Features of Client    
    :This is front-end of application.
    :It manages user-interface potionn.
    :It validates data entered by the user.
    :It dispacthes request to server program.
->Feature of Server
    :Perform back-end task.
    :recieve request from clients.
    :Execute database retrievals and updates.
    :Manages data integrity.
    :Dispacthes response to clients.
->Web Broswers
    :is a software program that is used to access the World Wide Web (WWW).
    :it allows users to view Web pages and navigate between them.
    :are known as Universal Client because they act as the common Client for all
     Web Base Application.
->Example of Web Broswers
    :Mozilla
    :Microsoft Internet Explorer (Microsoft Edge)
    :Opera
    :Chrome
    :Safari
    :Netscape
    :Brave
->Server Program and Server Systems
    =Server Program : refers to a program that waits for a request and provides service.
                    : a program that provides Service to a Client
    =Server System : a Computer that run many such Server Programs.
                   : a computer that have fast CPUs, large memories and powerful operating
                     system.
->Working of Server
    : A server offers one or more services
->Listening Mode of server
    : waiting for a client  to make a request.

->World Wide Web (WWW)
    :is an information sharing model that allows accessing information over a
     medium of the Internet.
    :is the collection of electronic documents that are linkt together.
    :information on WWW is always accessible, from anywhre in the world.
    :electronic documents known as 'Web Pages'.
    :collection of related Web pages are called 'Web Site'.
->Web Site
    : resides on a Server Computers that are located in around the world.
->Basic Architecture of WWW
    :Web Browser -> display information content.
    :Web Server -> transfer information to the client.
->3 Key standard
    :HTML -> Hyper Text Markup Language
    :URL -> Uniform Resource Locator
    :HTTP -> Hyper Text Transfer Protocol
->HTML
    :the authorized language used to create document on the WWW.
    :it makes document readable accross variety of computing plotforms.
->URL
    :uniquie address that identifies each web pages or resources on the Internet.
    :it indicates where web pages are stored on the Internet.
    :the standard way of addressing resources on the Intenet that are part of WWW.
    :are use by Web Browser to connect to specific Server and to get a specific
     document of the Web.

     Structure of URL
        protocol://ServerDomainName/Path
    Examples
        http://www.google.com
        http://192.168.100.1/download
->HTTP
    :is a simple protocol, which standardize the way requests are sent and processed.
    :is an application level protocol of the TCP/IP suite, which is used to deliver
     virtualy all files and other data on WWW.
    :it is used to transmit resources that are identified by URL.
->Features of HTTP protocol
    :Simple requeset-response model base protocol
    :Application later protocol built on TCP/IP
    :Plaint-text protocol (Non-Secure)
    :Stateless protocol
    :Does not define how network connection is initiate or managed
    :Standardized
->HTTP Request-response
    :a HTTP Client initiates a connection to the Web Server.
    :once the connection is established, it sends a Request message to the Server.
    :to this message, the server returns response.
->HTTP Request
    :has the following message format for transferring entities.
    :A request line, zero or more header lines, Ablank line which seperates the header
     from the message body.
->HTTP Request inlcudes
    :The method to be applied on the resources.
    :The identifier of the resource.
    :The protocol version in use.
->3 method use in HTTP
    :get
    :post
    :head
->method GET
    :is most frequently used method.
    :it is used by default to GET static content.
    :used to submit data from a HTML Web Page to the Server.
    :the data submitted will be sent as a part of the URL.

    ::in GET method
        ::Parameters are encoded  and passed along with the URL
        ::parameters are passed as name-value pair
        ::there is a physical restriction on the size of it being sent
->method POST 
    :is used to send data as part of the HTTP message body.
    :can send megabytes of information
    :request passess all its data of unlimited length
    :the data is invisible to the client
    :cannot be reloaded
->method head
    :similar to GET, except that it asks the server to return only the
     Response headers and not the content.
    :it is useful for client to check the characteristic of the resource
     without actually downloading it.

    ::the purpose of HEAD methos
        ::to determine the document's size.
        ::to know the document's modification time.
        ::to know general availability of a Web Page
->HTTP Response
    :is usually a program output and not a static file.
    :the Response message is a status line consist of the following:
        ::The protocol version
        ::Numeric Status Code
        ::Description of the status Code
->HTTP status code
    :the Response status line contains the status of processing of the 
     HTTPrequest.
     :Succcess status code :  200 -> meand 'OK'
     :HTTP Error codes are Standardized
        ::HTTP/1.0 200 OOK
        ::HTTP/1.0 404 Page Not Found
        ::HTTP/1.0 500 Internal Server Error

            :::1XX -> Indicates information messsage only
            :::2XX -> Indicates success of some kinds
            :::3XX -> Redirects the client to another URL
            :::4XX -> Indicates and error on Client's port.
            :::5XX -> Indicates an error on Server's port
->HTTP Response Headers
    :The response must contain header line describing the following:
        ::MIME-type of the data being sent in response
        ::Date and TIME stamp
        ::Ccontent size etc.
    * HTTP Response message body contains the required data.
->Web Servers
    :is a server program running  on a computer whose purpose is to server Web Pages
     to another computer when required.
    :common use of web server is to host websites
    :other uses such as gaming, data storage, running enterprise application, handling email, FTP,
     or other web uses.
    :many generic web servers also support server-side scripting using
     Active Server Pages (ASP), PHP, or other scripting language.
    :this mean that the behavior of the web server can be scripted in seperate files,
     while the actual server software remain unchanged.
    :this function is used to create HTML document dynamically as opposed to returning static documents.

    ::Examples of Web Servers:
        ::Apache Web Server
        ::Microsoft Internet Information Server (IIS)
        ::XAMPP (Bundle Server)
        ::WAMP (Bundle Server)
->Apache HTTP Server
    :commonly referred to as Apache
    :is a web server program not able for playing a key role in the initial growth of the World Wide Web (WWW)
    :the first web server software to exceed 100 million web site mile stone.
    :typically run on a Unix-like Operating system
    :developed for use on Linux
    :developed and maintain by an Open community of developers under the support and
     approval of the Apache Software Foundation (ASF).
    :run under variety of operating system including UNIX, Free BDS, Solaris,
     Novel Netware, OSX, Microsoft Windows, OS/2 ect.
    
    ::Features of Apache
        ::It implemeted as compiled modules which extend the core functionality,
          thus the range from server-side programming support to authentication scheme.
        ::Password-protected pages for a multiple of users (It support password authentication and digital certificates authentication)
        ::Customized error pages
        ::Displat of code in numerous levels of HTML, and the capability to determine at what level the browser can accept the content.
        ::Virtual Hosting allows one Apache installation to serve many different actual websites.
        ::usage and error logs in multiple and customizable formats
        ::Directory index directives to mutiple files.
        ::URl aliassing or rewritting with no fixed limit
        ::Robustness and security.
->Microsoft Internet Information Server (IIS)
    :2nd most popular Web Server software. It consist of Service including File Transfer Protocol (FTP), Hyper Text Transfer Protocol (HTTP),
     Simple Mail Protocol (SMTp), and others that enable a windows machine to manage Websites.
    :include various modules for security, logging compression and diagnostic.
    :Run on Windows Server and running costs.
    :prone to mre malware attacksm, and has a reputation as a less secure server option
    :the latest technology let you run PHP driven websites on the windows server runnng IIS, with the collaboration with Zend Technologies LTD.

    ::Feacture of IIS   
        ::IIS has a modular architecture. Modules, also called extensions, can be added or removed individually so that only modules required for 
          specific functionality have to be installed
        ::Security Module : used to perform manay taks related to security in the requesting processing pipeline. (Authentication Scheme, URL authentication)
        ::Content Module : used to perform task  related to content in the requesting-processing pipeline (Such as request for static pages, returning default pages etc.)
        ::Compression Module : use to perform task related to compression in the requesting-processing pipeline (Such as compression response, performing pre-compression of the staticcontent).
        ::Caching moduel : use to perform task related to caching in the requesting-processing pipeline (Such as storing processed information information in the memory on the server and using cached content in subsequent request for the same resourcces).
        ::Logging and Diagnostic Module: used to perform tasks related to Logging and Diagnostics in the requesting-processing pipeline (Such as passing information and processsing status to HTTP.sys for logging, reporting events, and tracking request currently executing in worker processes)
->XAMPP (Bundle Server)
    :XAMPP is a free and open-source cross platform Web Server Solution stack package, consisting mainly of Apache HTTP Server, MySQL database, and interpreter for scripts written in the PHP and Perl programming languages.
    :XAMPP's designers intended it for use only as a development tool, to allow Website designers and programmers to test their work on their own computer without any access to the Internet.
    :To make this as easy as possible many important security features are disabled by default. 
    :XAMPP sometimes used to actually Server Web Pages on the World Wide Web. 
    :XAMPP is also provided support for creating and manipulating databases in MySQL and SQL Lite among others.
    
    X: Cross-Platform 
    A: Apache 
    M: MySQL 
    P: PHP 
    P: Perl

    ::Benefits:
        ::Self contained, multiple instances of XAMPP can exist on a single computer, and any given instance can be copied from one computer to another.
        ::It automatically starts at system logon.
        ::You can start and stop Web Server and database stack with one command.
        ::Run in back ground.
        ::XAMPP is portable so you can carry it around on a thumb drive.
        ::The security settings are strict by default, nobody but you will be able to access the WebServer.
        ::PHP error reporting is enabled by default, which helps when debugging scripts.
->WAMP (Bundle Server)
    :WAMP is the bundle of Apache, MySQL and PHP for Windows. 
    :These are the things you need to run a dynamic web sites on your computer in Windows. i.e equal to XAMPP. 
    :WAMPs are packages of independently-created programs installed on computers that use a Microsoft Windows operating system.

    ::Benefits:
        ::Scripting language that can manipulate the information held in database and generate Web pages dynamically each time the content is requested by browser.
        ::Other packages are also included like phpMyAdmin which provides a GUI for database manager.

Some of the bundle servers are: 
LAMP:Linux, Apache, Mysql, PHP. 
SAMP:Solaris, Apache, Mysql, PHP.
MAMP:Mac OS, Apache, Mysql, PHP.

Part 2 Introduction to HTML
->HTML Introduction
    :HTML is the standard markup language for creating Web pages.
    :HTML stands for Hyper Text Markup Language
    :HTML describes the structure of Web pages using markup
    :HTML elements are the building blocks of HTML pages
    :HTML elements are represented by tags
    :HTML tags label pieces of content such as "heading", "paragraph", "table", and so on

    ::HTML Sample Document

    <!DOCTYPE html> 
    <html>
    <head>
    <title>Page Title</title> 
    </head> 
    <body> 
    <h1>My First Heading</h1> 
    <p>My first paragraph.</p> 
    </body> 
    </html>

page 24 pdf
