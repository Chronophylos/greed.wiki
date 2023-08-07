# Greed Configuration Documentation

The Greed configuration is a TOML (Tom's Obvious, Minimal Language) file that allows you to customize how the Greed price-watching tool behaves. This document provides an overview of the available configuration options and how to use them effectively.

- [Config Structure](#config-structure)
- [Sites Configuration](#sites-configuration)
- [Notifiers](#notifiers)
- [Rules](#rules)
- [Transformers](#transformers)
- [Selenium Configuration](#selenium-configuration)
- [Ntfy Configuration](#ntfy-configuration)
- [Reading the Configuration](#reading-the-configuration)

## Config Structure

The main configuration file consists of the following sections:

1. `user_agent` (String, optional): The user agent string used for HTTP requests. If not provided, it will default to "greed/0.1.0" (or whatever version you're using).

2. `selenium` (Object, required): Configuration for the Selenium WebDriver, used to load dynamic websites.

4. `ntfy` (Object, required): Configuration for Ntfy notifications.

5. `sites` (Array of Objects, required): Array of site configurations, each defining a website to monitor.

## Sites Configuration

The `sites` array contains individual website configurations. Each site has the following properties:

- `name` (String, required): A unique name for the site configuration.

- `url` (String, required): The URL of the website you want to monitor.

- `interval` (Duration, optional): The time interval (in seconds) between checks for website changes. Default is 1 hour.

- `use_browser` (Boolean, optional): Set this to `true` if you want to use a browser (Selenium WebDriver) to load dynamic websites. Default is `false`.

- `selector` (String, required): A CSS selector used to identify the element on the page whose content you want to monitor.

- `transformers` (Array of Transformer Objects, optional): An array of transformers to apply to the selected content before applying rules. See the [Transformers](#transformers) section for more details.

- `rules` (Array of Rule Objects, required): An array of rules to apply to the monitored content to trigger notifications. See the [Rules](#rules) section for more details.

- `notifiers` (Array of Notifier Objects, required): An array of notifiers to determine how and where to send notifications. See the [Notifiers](#notifiers) section for more details.

## Notifiers

The `notifiers` array in each site configuration specifies how and where notifications are sent when a rule is triggered. Currently, Greed supports the following notifier:

- `Ntfy`: Sends notifications using Ntfy, a command-line notification tool.

## Rules

The `rules` array in each site configuration defines the conditions for triggering notifications based on the monitored content. Greed supports the following rule types:

- `OnChange`: Triggers a notification when the content changes from the previous check.

- `OnChangeFrom`: Triggers a notification when the content changes from a specific value.

- `OnChangeTo`: Triggers a notification when the content changes to a specific value.

- `OnChangeFromTo`: Triggers a notification when the content changes from one specific value to another.

- `OnDecrease`: Triggers a notification when the content decreases from the previous check.

- `OnIncrease`: Triggers a notification when the content increases from the previous check.

- `LessThan`: Triggers a notification when the content is less than a specified threshold (a floating-point number).

- `LessThanOrEqualTo`: Triggers a notification when the content is less than or equal to a specified threshold.

- `EqualTo`: Triggers a notification when the content is equal to a specified threshold.

- `MoreThan`: Triggers a notification when the content is more than a specified threshold.

- `MoreThanOrEqualTo`: Triggers a notification when the content is more than or equal to a specified threshold.

## Transformers

Transformers allow you to modify the monitored content before applying rules. They run in series as defined in the configuration. The following transformers are supported:

- `RegexExtract`: Extracts content using a regular expression. Specify the `regex` property as a string with a valid regular expression and one or more capture groups. All matching capture groups are concatenated.

- `Replace`: Replaces content using a simple string replacement. Specify the `from` property with the content to replace and the `to` property with the replacement value.

## Selenium Configuration

The `selenium` object contains configuration options for the Selenium WebDriver, which is used to load dynamic websites. It has the following properties:

- `url` (String, required): The URL of the Selenium WebDriver server.

- `driver` (String, required): The type of Selenium WebDriver to use. Supported values are "Chrome" and "Firefox".

## Ntfy Configuration

The `ntfy` object contains configuration options for Ntfy notifications. It has the following properties:

- `server` (String, optional): The URL of the Ntfy server to use for notifications. Default is "https://ntfy.sh".

- `topic` (String, required): The topic or channel to which Ntfy notifications will be sent.
