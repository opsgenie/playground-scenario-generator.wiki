# Playground Scenario Generator
OpsGenie Playground enables you to get started with OpsGenie and various monitoring, ticketing, and collaboration tools. No setup needed.

Playground scenario generator lives at the heart of the OpsGenie's playground. It allows playground users to activate problematic scenarios through a simple web interface. Dynatrace's easyTravel application is integrated by default.

Although it is used for a specific purpose in our environment, you can also use this application to access/run jobs on different machines. Currently, there is no persistent storage used to keep the state of the running scenarios; so, in the case of application restart all scenarios are disabled by default.

* [Architecture](https://github.com/opsgenie/playground-scenario-generator/wiki/Architecture)
* Scenario Generator Main Server
* Scenario Generator Agent
* Integrating with EasyTravel
* Integration with other applications
