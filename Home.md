# Swan Wiki

This wiki is designed for application developers who wish to learn Swan mostly by example. It tries to cover the most important scenarios and capabilities of the library. We are open to contributions of all kinds including code and documentation.

## Index

* Terminal: An all-in-one, thread-safe, easy to use, standard otuput writer, standard error writer, diagnostics writer, log message forwarder, and standard input reader. Use the Swan Terminal to replace your typical `Console.WriteLine` and `Debug.WriteLine` calls with something useful and professional.

* Runtime: A cross-platform application information and component provider. Call the Swan `Runtime` to extract useful details about the your application's runtime environment. Use cases include creating single instance applications, obtaining application metadata, getting a list of loaded assemblies, and using the built-in IoC Container and Message hub components.

* Network: Swan contains multiple networking components, but the root `Network` class easily lets you do stuff like querying DNS records of any kind, obtaining the date and time from an NTP server, finding out your public IP address, and retrieving network interface configuration of the host machine.

* AppWorkerBase: Located under the `Abstractions` namespace, it provides a base class for implementing background application tasks or services. For example, a good use case for extending this class would be to call a REST service on a given time interval or schedule and react accordingly, depending on the result of the call.

* SettingsProvider: Provides an easy way of implementing JSON-based, strongly-typed configuration files that are well-documented. Simply create a POCO object, annotate your properties with `System.ComponentModel.DataAnnotations` such as `Display` and `DefaultValue` and start reading and writing settings via `SettingsProvider<MyAppSettings>.Instance`

* SingletonBase: An abstract class that is used to implement the singleton pattern. Simply extend by declaring `class MySingleton : SignletonBase<MySingleton>` and ensure there is a private, parameterless constructor.

* ArgumentParser: Provides a way to create an argument scheme for your CLI application, daemon or service. It allows you to document, validate and parse command-line arguments for your own application as a strongly typed object. Simply create a POCO, annotate its properties with `ArgumentOption` attributes and call `ArgumentParser.Default.ParseArguments(args, optionsInstance)`

* DependencyContainer: A lightweight IoC Container to help you write applications that are decoupled from concrete types. It is capable of managing the life cycle of named and unnamed registrations. The recommended use of this component is to call it via `Runtime.Container`.

* MessageHub: A simple Publisher-Subscriber pattern implementation. It's a good alternative when your application requires independent, long-running processes to communicate with each other without the need for events which can make code difficult to write and maintain. The recommended use of this component is to call it via `Runtime.Messages`.

* ProcessRunner: A very easy-to-use process launcher. Good usage scenarios include reading the output stream of program that produces binary data such as a video encoder or video decoder, or simply implementing OS-specific functionality by calling the command and parsing the output. The `ProcessRunner` supports various ways of calling external processes but here is a very simple example: `var data = await ProcessRunner.GetProcessOutputAsync("dotnet", "--help");`

* BitmapBuffer: It keeps coming up as a forum question all the time: efficiently converting back and forth between a bitmap and a byte array is not a straight-forward task for most. `BitmapBuffer` converts and image into an array of bytes, lets you change those bytes, and turn those bytes back into a `Bitmap`. -- And it does so very quickly and efficiently.

* CsvReader and CsvWriter: A lot of the times, us developers are in need of a simple, lightweight CSV reader and writer. Swan provides both: It lets you write CSV data directly as a collection of values, a collection of strings or more conveniently, as objects. When it comes to reading CSV data, it can also parse it as objects or output the values of each row of CSV as a list of strings.

* Json: An alternative to the beloved JSON.NET. Use this JSON serializer/deserializer for simple scenarios. It handles collections, arrays, objects and primitives seamlessly. It's fast, it avoids circular references automatically, and it is suitable for most, non-complex scenarios.

* Connection: Represents a TCP network connection either on the server or on the client. It provides access to the input and output network streams. It is capable of working in 2 modes. Typically on the server side you will need to enable continuous reading and events. On the client side you may want to disable continuous reading and use the Read methods available. Use the Connection class to write client-server software.

* ConnectionListener: TCP Listener manager with built-in events and asynchronous functionality. This networking component is typically used when writing server software.

* JsonClient: Easily make authenticated or unauthenticated HTTP REST service calls from your application. It can be as easy as calling the GET method and parsing JSON data automatically: `var response = await JsonClient.Get<ServiceResponse>("https://www.some-domain-here.com/api");`

* SmtpClient: The standard SMTP client in the .NET framework chokes when sending multiple items in parallel. Swan's SMTP client proves more robust and capable of handling simultaneous delivery of SMTP messages.

* Extensions: Importing the `Unosquare.Swan` namespace will instantly give you a number of useful extension methods tailored for byte arrays, dates, strings, and value types in general. 