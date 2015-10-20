This page explains the format of the data stored to record user interactions with the Widget (these are captured through the HTTP API).
This data is stored using the [Tin Can API](http://tincanapi.com).
When possible, existing vocabulary from the [registry](https://registry.tincanapi.com) has been used.

References:
 * [Best practices](http://blog.saltbox.com/blog/2012/11/28/making-statements-tin-can-api-best-practices/)

# Verbs
 * _initialized_
  * Description: Widget or command line session is started.
  * URI: http://adlnet.gov/expapi/verbs/initialized
 * _terminated_
  * Description: Command line session is ended (i.e., the dialog is closed).
  * URI: http://adlnet.gov/expapi/verbs/terminated
 * _created_
  * Description: Creation of a device or a link in the network map.
  * URI: http://activitystrea.ms/schema/1.0/create
 * _deleted_
  * Description: Removal of a device or a link in the network map.
  * URI: http://activitystrea.ms/schema/1.0/delete
 * _updated_
  * Description: Updating details of a device or a link in the network map.
  * URI: http://activitystrea.ms/schema/1.0/update
 * _used_
  * Description: Using command line.
  * URI: http://activitystrea.ms/schema/1.0/use
 

# Activities
 * _Widget_
  * Description: Use of a PTAnywhere widget
  * URI: Widget URI
  * Type: http://adlnet.gov/expapi/activities/simulation
 * _Device_
  * Description: a device in the network
  * URI: http://ict-forge.eu/widget/packerTracer/{device-type}
  * Type: http://adlnet.gov/expapi/activities/simulation
 * _Link_
  * Description: a link between two devices
  * URI: http://ict-forge.eu/vocab/activities/link
  * Type: http://adlnet.gov/expapi/activities/simulation
 * _Command line_
  * Description: A command line session within a device
  * URI: [Widget URI]/device/[has of the device name]/console
  * Type: http://ict-forge.eu/vocab/activities/command-line

# Result
 * _response_
  * Description: A String which is the main outcome of the associated activity.
 * _extensions_
  * Description: PTAnywhere specific information related to this specific usage.
  * http://pt-anywhere.kmi.open.ac.uk/extensions/device/type
    * Description: Type of device.
    * _Example_: ``pcDevice``
  * http://pt-anywhere.kmi.open.ac.uk/extensions/device/name
    * Description: Name of device.
    * _Example_: ``PC0``
  * http://pt-anywhere.kmi.open.ac.uk/extensions/device/uri
    * Description: URI of the device in the web application.
    * _Example_: ``http://192.168.34.202:8080/api/v1/sessions/FsKBvJz2QJ6ZqFenNrUXuw--/devices/6_XQ47bDTs.aEov.uV4d4g--/``
  * http://pt-anywhere.kmi.open.ac.uk/extensions/device/position
    * Description: Position of the device in the application.
    * _Example_: ``{ "x": 1.10, "y": 10.2 }``
  * http://pt-anywhere.kmi.open.ac.uk/extensions/device/link/uri
    * Description: URI of the link in the web application.
    * _Example_: ``http://192.168.34.202:8080/api/v1/sessions/FuTzAesoRdm8gb7QVt2Yqw--/links/dn2ODbueTo2csHaCCQaaHQ--``
  * http://pt-anywhere.kmi.open.ac.uk/extensions/endpoints
    * Description: Endpoints of a link.
    * _Example_: ``[ { "device": "Switch0", "port": "FastEthernet0/3" }, { "device": "MySwitch", "port": "FastEthernet0/9" } ]``

# Context
 * _registration_
  * Description: session id associated to the use
 * _context activities_
   * _parent_: _Device_, _Link_ and _Command line_ are subactivities of the widgets where they are embedded.