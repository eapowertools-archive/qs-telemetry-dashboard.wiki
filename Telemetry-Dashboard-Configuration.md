In the load script, there are a few things to be aware of.

This variable controls the number of days of logging data to load. Please be aware that for enterprise customers, you may want this set to a relatively low number (30-60 days for example), since the load times and size of the resulting app can be quite large if you set it very high.
![](https://raw.githubusercontent.com/wiki/eapowertools/qs-telemetry-dashboard/imgs/config1.png)


This section controls the logging locations. If you (or your customer) used custom locations for your logs, then you will need to edit these first two conections. The last two are created as part of the installation package.
![](https://raw.githubusercontent.com/wiki/eapowertools/qs-telemetry-dashboard/imgs/config2.png)


Note that the data model has some island tables. This is normal, as these are used for high level deployment info, and not associated to the logging data used in the rest of the app.
![](https://raw.githubusercontent.com/wiki/eapowertools/qs-telemetry-dashboard/imgs/config3.png)
