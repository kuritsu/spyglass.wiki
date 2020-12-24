# Spyglass: Magnifying the status of almost everything

## Concepts

### Target
Target of a monitoring operation.

Fields
- Alias (in the form /Parent1/Parent2/TargetAlias)
- Description: Description of the target
- Url: URL of the target 
- View (Displays the target status)
  - Image primary (url)
  - Image secondary (url)
  - Color primary (if Image primary defined, ignored)
  - Color secondary (If Image secondary defined, ignored)
  - Display: Percent, GreenRed
- Status (0 - 100)
- Critical (boolean/yes, no)
- StatusDescription (String)
- Monitor (Gets the status of the target, when using a pull strategy)
  - MonitorId (Id of the monitor)
  - Params (Monitor parameters)
    - ParamName: Value
    - ParamName: "${secret:secretName}"
    - 

### Monitor
Monitors a target. Returns a value from 0 to 100.

Fields





