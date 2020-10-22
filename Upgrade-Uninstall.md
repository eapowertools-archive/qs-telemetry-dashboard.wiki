 ## Upgrading/Uninstalling
  - To upgrade the version of the Telemetry Dashboard, simply download the latest .exe file and run the application (or from the command line with the `-initialize` flag).  
\  
\  
## Uninstalling
Uninstalling the telemetry dashboard consists of a few steps:
- delete the `TelemetryDashboard` folder from the Qlik Share folder
- remove the `Telemetry Dashboard` app in the QMC
- remove the `TelemetryMetadata` and `EngineSettingsFolder` data connections in the QMC
- remove the `TelemetryDashboard-1-Generate-Metadata` task in the QMC

After these 4 steps, the telemetry metadata application will be completely removed from the environment.