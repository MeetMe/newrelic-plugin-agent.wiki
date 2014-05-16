Writing new plugins for the agent is comprised of multiple steps:

1. Setting up the development environment
2. Creating the plugin for the agent
3. Creating dashboards for the agent

# Step 1: Setting up the development environment
The development environment for the newrelic-plugin-agent uses Vagrant and docker to provide a repeatable, automated setup for the environment required for the new plugin. If you're writing a plugin for "Daemon X", getting an environment setup where the maintainers and other developers can work with your code against "Daemon X" is an important first step. It will not only help with testing your pull-request, but it will also provide a way for other developers to work with your code.