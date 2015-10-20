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
  * Description: Use of a widget
  * URI: http://ict-forge.eu/widget/packerTracer
 * _Device_
  * Description: a device in the network
  * URI: Device URI
  * Type: http://ict-forge.eu/widget/packerTracer/{device-type}
 * _Link_
  * Description: a link between two devices
  * URI: Link URI

# Context
 * _registration_
  * Description: session id associated to the use
 * _extensions_
   * _endpoints_
     * Description: Array of two devices (represented by their URI) which are connected by a link.