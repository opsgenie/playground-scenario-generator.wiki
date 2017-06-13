**easyTravel** is Dynatrace's demo application. It is a great application to showcase common error patterns and a great way to start with Dynatrace. You can find more information about easyTravel in [Demo Applications - easyTravel page](https://community.dynatrace.com/community/display/DL/Demo+Applications+-+easyTravel)

Scenario generator is integrated with easyTravel by default. 

All you need to do is to specify which error patterns you want users to enable/disable from a config file.

Scenario generator agent, living in the same machine with easyTravel, will provide necessary REST endpoints to the main application.

You can also specify the minimum and maximum duration for a scenario. Then, users will be able to choose how many seconds they want the scenario to run within the given limits.

You can find more information in [the configuration page](https://github.com/opsgenie/playground-scenario-generator/wiki/Configuration) about how to configure your application to work with easyTravel.