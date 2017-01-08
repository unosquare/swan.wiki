# Swan Wiki

This wiki is designed for application developers who wish to learn Swan mostly by example. It tries to cover the most important scenarios and capabilities of the library. We are open to contributions of all kinds including code and documentation.

## Index

* Terminal: An all-in-one, thread-safe, easy to use, standard otuput writer, standard error writer, diagnostics writer, log message forwarder, and standard input reader. Use the Swan Terminal to replace your typical `Console.WriteLine` and `Debug.WriteLine` calls with something useful and professional.

* Runtime: A cross-platform application information and component provider. Call the Swan `Runtime` to extract useful details about the your application's runtime environment. Use cases include creating single instance applications, obtaining application metadata, getting a list of loaded assemblies, and using the built-in IoC Container and Message hub components.

* Network: Swan contains multiple networking components, but the root `Network` class easily lets you do stuff like querying DNS records of any kind, obtaining the date and time from an NTP server, finding out your public IP address, and retrieving network interface configuration of the host machine.

* AppWorkerBase: Located under the `Abstractions` namespace, it provides a base class for implementing background application tasks or services. For example, a good use case for extending this class would be to call a REST service on a given time interval or schedule and react accordingly, depending on the result of the call.

* SettingsProvider: Provides an easy way of implementing JSON-based, strongly-typed configuration files that are well-documented. Simply create a POCO object, annotate your properties with `System.ComponentModel.DataAnnotations` such as `Display` and `DefaultValue` and start reading and writing settings via `SettingsProvider<MyAppSettings>.Instance`

* SingletonBase: An abstract class that is used to implement the singleton pattern. Simply extend by declaring `class MySingleton : SignletonBase<MySingleton>` and ensure there is a private, parameterless constructor.