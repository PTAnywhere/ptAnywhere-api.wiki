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
  * Parent activity: _Widget_
 * _Link_
  * Description: a link between two devices
  * URI: http://ict-forge.eu/vocab/activities/link
  * Type: http://adlnet.gov/expapi/activities/simulation
  * Parent activity: _Widget_
 * _Command line_
  * Description: A command line session within a device
  * URI: [Widget URI]/device/[has of the device name]/console
  * Type: http://ict-forge.eu/vocab/activities/command-line
  * Parent activity: _Widget_

# Context
 * _registration_
  * Description: session id associated to the use
 * _context activities_
   * _parent_: _Device_, _Link_ and _Command line_ are subactivities of the widgets where they are embedded.