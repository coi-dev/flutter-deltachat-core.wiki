The Flutter Delta Chat Core plugin is a Flutter plugin (https://flutter.io/docs/development/packages-and-plugins/developing-packages) which provides IMAP/SMTP chat functionality by using the Delta Chat Core (https://github.com/deltachat/deltachat-core) and providing an API for consuming Flutter clients.

# Usage

The DCC is integrated as a sub module within the Delta Chat Core Plugin. To avoid compatibility problems a specific tag / release is always used instead of the latest development release on master.

To upgrade the core perform the following actions:

* Every core update should have a corresponding GitHub ticket
* Visit https://github.com/deltachat/deltachat-core/releases and select the version you want
* Navigate to _delta_chat_core/android/jni/messenger-backend_
* Checkout the version (e.g. _git checkout v0.40.0_)
* Build the new core via NDK (add _/path/to/your/android-ndk-r14b_ to you PATH and execute the example project)
* Verify the app is still working as intended, if problems occur they should be fixed immediately
* As soon as everything is working commit and push to the Delta Chat Core Plugin repository (leave the messenger-backend folder)

# API

This area covers the API provided by the plugin.
General structure and flow

The plugin supports two general flows:

1. The active requesting / setting of information via **MethodChannels** leading to a "direct" but async response
1. The registering of listeners via **EventChannels** which produces a stream of response events

Both models are support through direct calls within the plugin. Further information regarding the general Flutter approach to handle Flutter to native (Android / iOS) communication can be found in the official documentation (https://flutter.io/docs/development/platform-integration/platform-channels).

# MethodChannel request

If the app needs to get or set information in the Delta Chat Core (DCC) it calls one of the provided plugin methods. Every call related to a MethodChannels (https://docs.flutter.io/flutter/services/MethodChannel-class.html) is async and has to be handled that way (https://www.dartlang.org/guides/language/language-tour#asynchrony-support). For visualization please look int the Diagrams area below.

* A method call always produces an answer, but it can be null. Answers for e.g. setters will be Future<void> and should be ignored by the caller
  * Returning a value is mandatory to provide the information to the caller if the async call is finished
  * MethodChannels should use the following MessageCodecs
    * StringCodec: If only single Strings should be transferred (https://docs.flutter.io/flutter/services/StringCodec-class.html)
    * StandardMessageCodec: If any default data type should be transferred. This type is also used for multiple values (use a List or Map) if no nesting is performed (https://docs.flutter.io/flutter/services/StandardMessageCodec-class.html)
    * JSONMessageCodec: If complex data with nesting is transferred (https://docs.flutter.io/flutter/services/JSONMessageCodec-class.html)
* Adding new methods required the following steps:
  * Implement the call in a Plugin Dart Sub Class
  * Implement the call in a Plugin Java Sub Class
  * Verify the JNI call against the DCC is existing and working
  * For now only the existing MethodChannel should get used, no new channels should get created
  * All calls require matching constants on the Dart and Java side to connect the calls. Avoid using inline Strings.
  *  General functionality (e.g. error handling) should be added in the AbstractCallHandler.java or a similar helper / class in the Dart part
     *  For error checks or other often needed helper methods look into those classes instead of re-implementing functionality

# EventChannels

If the app needs continuous information about data, e.g. for incoming new mails or to keep track of the login progress EventChannels should get used. See (https://docs.flutter.io/flutter/services/EventChannel-class.html) for more information. For visualization please look int the Diagrams area below.

* Calling the listen method on the plugin registers a listener for a given event type
  * The plugin registers a Flutter stream listener and also propagates the list request via MethodChannel down to the Java and JNI area context
  * The plugin (Java part) pushes upcoming events on the Event Channel with the given event type. Every registered listener is notified
* Calling the removeListener method on the plugin removes the listener
  * App should call removeListener at least in the dispose method of the listening widget (https://docs.flutter.io/flutter/widgets/State/dispose.html)
* Both sides (Java and Flutter / Dart) of the plugin keeping track of registered listeners
  * Java manages listeners from Java to JNI and propagates calls to the EventChannel
  * Dart manages listeners from the calling app to Dart / Flutter to receive EventChannel events and push them to the callers callback method
* Every pushed event is from Type Event and contains:
  * integer eventId, this allows the verification of event relevance for a caller (even though this shouldn't be needed normally, as one stream per event Id is used)
  * object data1, first payload object which carries most of the relevant information (exist nearly always)
  * object data2, second payload object which contains additional information if existing (exists only some times)
* The EventChannel normally shouldn't need further extensions in the plugin part, as the calling app provides a callback method implementation which handles the actual handling of the event
* An EventChannel is active as long as at least one listener exists

# Diagrams

## Description

https://github.com/open-xchange/flutter-deltachat-core/blob/develop/documentation/overview.png

![Description](https://github.com/open-xchange/flutter-deltachat-core/blob/develop/documentation/overview.png)

## MethodChannel flow

Simplified version of the MethodChannel flow provided by the plugin.

![MethodChannel flow](https://github.com/open-xchange/flutter-deltachat-core/blob/develop/documentation/method-channel.png)

## EventChannel flow

Simplified version of the EventChannel flow provided by the plugin.

![EventChannel flow](https://github.com/open-xchange/flutter-deltachat-core/blob/develop/documentation/event-channel.png)