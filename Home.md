# The Metta wiki!

## What is Metta
Metta is an information security preparedness tool.

This project uses Redis/Celery, python, and vagrant with virtualbox to do adversarial simulation. This allows you to test (mostly) your host based instrumentation but may also allow you to test any network based detection and controls depending on how you set up your vagrants.

The project parses yaml files with actions and uses celery to queue these actions up and run them one at a time without interaction. This takes away the need for any manual actions across your vagrants and will allow you to programmatically chain together actions into scenarios for detection rule validation, vendor testing, or creating events for your security team to triage.

## Why Metta
Metta (Pali) Loving kindness, gentle friendship; a practice for generating loving kindness said to be first taught by the Buddha as an antidote to fear. It helps cultivate our natural capacity for an open and loving heart and is traditionally offered along with other Brahma-vihara meditations that enrich compassion, joy in the happiness of others and equanimity. <b>These practices lead to the development of concentration, fearlessness, happiness and a greater ability to love.</b>

In other words, running adversarial simulations to test your network and EDR devices should elevate your happiness levels and decrease those fear levels. It also makes the Blue Team feel loved.

## FAQ
1. Doesn't atomic testing do this? 
Yes, but it is a manual tool. We've ported a bunch of the functionality into Metta. 

2. Doesn't $X do this?
Maybe, create an GitHub issue and we'll see if it makes sense to partner or port the functionality.

3. I changed some code but things aren't working like they should. Any ideas?
Try stopping your start_vagrant_celery.sh session and restarting it should pick up changes you made. In general it keeps the state of your code until you restart it. Didn't work? create a GitHub issue and/or ping carnal0wnage on Twitter.

## Ideas/Issues/Suggestions
Please create a issue via Github.

## Install
See the [setup.md](https://github.com/uber-common/metta/blob/master/setup.md) page

## Running Metta
See the [Running Metta](https://github.com/uber-common/metta/wiki/Running-Metta) wiki page

## Actions
See the [Actions](https://github.com/uber-common/metta/wiki/Actions) wiki Page


## Scenarios
See the [Scenarios](https://github.com/uber-common/metta/wiki/Scenarios) wiki Page





