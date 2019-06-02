*What SOA provides?*
1. Ability to upgrade or replace modules independently, without the need to change the rest of the solution.
1. Ability to have partial functionality of the solution already working and deployable to production (gold prices in usd) while additional functionality is development (currency exchange rates)
1. Clearer separation of dependancies, no need to install npm for backend services or import http api libraties for mqtt server project.

--------------------------------------------------------
Why MQTT?



--------------------------------------------------------
Why this MQTT ?

* hive not free
* rabbit requires plugin and installation on host (erlang), has issues with QoS2 (duplicate messages)
* having server implementation in solution gives more control on what functionality should be implemented, and on possible bugtracking through logging 

--------------------------------------------------------