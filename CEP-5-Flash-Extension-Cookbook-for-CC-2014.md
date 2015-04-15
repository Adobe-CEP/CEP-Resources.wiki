This cookbook is a step by step guide and tips for creating CEP 4.0 Flash Extensions/Services for Creative Suite CC applications.

* [CEP Extensions](#cep_extensions)
* [Types and Examples](#types_and_examples)
* [Porting to CEP 4.0](#porting)
* [Development](#development)
* [Locale information](#locale)

<a name="cep_extensions"></a>
# CEP Extensions
CEP (formerly CSXS) Extensions extend the functionality of the host application that they run in. It can be a Service or a plain Extension:
* Service - A web server hosted application that provides some value to the user. Users can subscribe to services. Some services are available purely through web browsers or online. Some services have a local system component (see Extension below.) Some services have no UI or are not available through web browsers; but, are only available to users through local system extensions.
* Extension - A component available to user's local systems. Extensions may or may not communicate to services. Extensions are loaded into applications through the PlugPlug Library architecture.

<a name="types_and_examples"></a>
# Types and Examples
Types and Examples: Currently five types of CEP extensions can be created - Panel, Modal Dialog, Modeless Dialog, Tooltip, and Custom.
* The Panel type of extension behaves like any other application panel. It can be docked, participates in workspaces, has fly-out menus, and is re-opened at start-up if open at shutdown. Kuler is a current example of the Panel type of extension. The corresponding type identifier in extension manifest is Panel.
* The Modal Dialog type opens a new window and forces the user to interact with the window before returning control to the host application. The corresponding type identifier in extension manifest is ModalDialog.
* The Modeless Dialog type opens a new window and but doesn't forces the user to interact with the host application. The corresponding type identifier in extension manifest is Modeless.
* The Tooltip window is for creating floating and chromeless windows. The former ConnectionsHome extension used to use this type of window. Tooltip window has been deprecated since CS6.
* The Custom type is a window type used by SearchForHelp extension.

<a name="porting"></a>
# Porting to CEP 4.0
In CS5/5.5, extensions were compiled with Flex 3.4 SDK and CSXSLibrary 2.0.
In CS6, extensions can either be compiled with Flex 3.4 and CSXSLibrary 2.0, or Flex 4.5 and CSXSLibrary 3.0.
In CC, extensions can either be compiled with Flex 3.4 and CSXSLibrary 2.0, Flex 4.5 and CSXSLibrary 3.0, or Flex 4.5 and CSXSLibrary 4.0.
With Flex 3.4 and CSXSLibrary 2.0, the same extension can run in CS5, CS6 and CC.
With Flex 4.5 and CSXSLibrary 3.0, extensions can take advantage of new APIs and features, but can only run in CS6 and above.
With Flex 4.5 and CSXSLibrary 4.0, extensions can take advantage of new APIs and features, but can only run in CC and above.
Since CSXSLibrary 3.0 and above is compiled with Flex 4.5, extensions porting to CSXSLibrary 3.0, or CSXSLibrary 4.0, must also port to Flex 4.5 (or vice-versa), using one without the other is not supported.
## Porting to Flex 4.5 SDK
Extension developers that want to update their extension to use Flex 4.5 SDK should follow these steps:
1. Configure your extension to build with Flex 4.5 (for example, update the Flash Builder project configuration)
2. Remove CSXSLibrary 2.0 from the extension's library path and replace it with the latest CSXSLibrary 3.0 or CSXSLibrary 4.0.
Include the Flex MarshallingSupport class in your extension. This setting is required by StageManager and prevents runtime errors such as scaling issues in your extension. Add the following compiler argument:
```
-includes=mx.managers.systemClasses.MarshallingSupport
```
Update the XML namespaces used in your extension's MXML:
Before (Flex 3.4):
```
xmlns:mx="http://www.adobe.com/2006/mxml"
```
Now (Flex 4.5):
```
xmlns:fx="http://ns.adobe.com/mxml/2009"
xmlns:mx="library://ns.adobe.com/flex/mx"
xmlns:s="library://ns.adobe.com/flex/spark"
```
General advice on porting from Flex 3 to Flex 4 is outside the scope of this documentation. This DevNet article provides a good starting point: http://www.adobe.com/devnet/flex/articles/flex3and4_differences.html

## Porting to CSXSLibrary 3.0 and above
CSXSLibrary 3.0 extends the API provided in CSXSLibrary 2.0. To ease the porting process for clients, all CSXSLibrary 2.0 APIs are fully functional in 3.0. However, many APIs have been deprecated. Therefore when you first recompile your project with CSXSLibrary 3.0 you will likely see a number of compiler warnings about using deprecated APIs.

Deprecated APIs are still fully functional in CSXSLibrary 3.0 but not in CSXSLibrary 4.0 (any deprecated API in CSXSLibrary 3.0 has had it's functionality removed in CSXSLibrary 4.0).

The main API changes are:
* CSXSWindowedApplication is deprecated in favour of a new base class, 'CSExtension'
* CSXSInterface is deprecated in favour of a re-designed core class, 'CSInterface'

There is one breaking change which clients should be aware of:
### Breaking change to CSXSWindowedApplication
CSXSWindowedApplication has been changed to inherit directly from mx:Application, rather than mx:WindowedApplication. The class's API and behaviour remains identical - only the inheritance hierarchy has changed.

Therefore clients moving to CSXSLibrary 3.0 and continuing to use CSXSWindowedApplication should ensure that they do not cast their base class to WindowedApplication anywhere in their code. Clients should instead cast to CSXSWindowedApplication or mx:Application.

This change has enabled the CEP team to remove the modified version of mx:WindowedApplication from CSXSLibrary. This limited which builds of Flex 4.5 SDK extensions could be built with.

Clients who do not recompile with CSXSLibrary 3.0 or 4.0 are unaffected by this change.

### CSXSWindowedApplication -> CSExtension
CSXSWindowedApplication has been deprecated. CSExtension is now the recommended base class for extensions.
There are several benefits to using CSExtension.
* The class's API is limited to APIs which are expected to work in the context of CS extensions. Several APIs on the regular Flex WindowedApplication are non-functional for various reasons:
* Certain APIs are not supported by APE (e.g. autoExit, exit(), menu)
* Certain window operations are not intended to be supported for extensions (e.g. maximize(), maximizable, transparent)
* Extensions are loaded as sub-applications of StageManager, so APIs for top-level applications are redundant (e.g. applicationId, backgroundFrameRate, dockIconMenu)
* Several CEP-specific APIs have been added for developers' convenience (e.g. extensionId, panelMenu, swfPath)
* The implementation has been tuned to CEP context. For example, certain window operations (e.g. toggling visibility) require interaction with StageManager. CSExtension abstracts over this complexity.
* Enables use of Spark skinning API - CSExtension is based on Spark WindowedApplication, whereas CSXSWindowedApplication was based on mx:WindowedApplication.

To use CSExtension in your extension, use this MXML:
```
<csxs:CSExtension
    xmlns:fx="http://ns.adobe.com/mxml/2009"
    xmlns:mx="library://ns.adobe.com/flex/mx"
    xmlns:s="library://ns.adobe.com/flex/spark"
    xmlns:csxs="com.adobe.csxs.core.*">
    <!-- insert components here -->
</csxs:CSExtension>
```
There are many resources available online about migrating from Halo to Spark components.
### CSXSInterface -> CSInterface
In CSXSLibrary 2.0, CSXSInterface was the core class through which an extension interacted with a host application and PlugPlug Library. In CSXSLibrary 3.0 and 4.0, CSXSInterface is deprecated and replaced by CSInterface.

There are two key differences between CSXSInterface and CSInterface.
* Improved performance
* API simpler and easier to use
CSXSInterface example:
```
var result:SyncRequestResult = CSXSInterface.instance.getHostEnvironment();
if (result.status == SyncRequestResult.COMPLETE)
{
    var hostEnv:HostEnvironment = result.data as HostEnvironment;
    ...
}
```
CSInterface equivalent:
```
var hostEnv:HostEnvironment = CSInterface.instance.hostEnvironment;  // throws RequestError in case of runtime error
```
Not all CSXSInterface APIs have direct replacements in CSInterface. The ASDocs for the deprecated APIs state the recommended replacement.
* Some APIs have replacements in Flex SDK. For example, CSXSInterface.launchBrowser(..) is replaced by flash.net.navigateToURL(..).
* Some APIs have replacements in the new CSExtension base class (or CSXSWindowedApplication). For example, the CSXSInterface.requestStateChange(..) method allows an extension to change its window appearance (such as toggling its visibility). This API is redundant as extensions can use the CSExtension or CSXSWindowedApplication to modify window appearance.

<a name="development"></a>
# Development
CEP extensions can interact with applications using the application's scripting interface. Scripts can be written to automate tasks or to invoke an application feature from the extension. Adobe Flash, Adobe Dreamweaver, and Adobe Fireworks use the core JavaScript APIs. Adobe InDesign, Adobe InCopy, Adobe Illustrator, and Adobe Photoshop provide scripting APIs that use ExtendScript.

The CSXSInterface class (belongs to the core package) provides interfaces to the CSXS Infrastructure in order to call and receive events from the Infrastructure. The CSXSLibrary API Reference gives more detailed information regarding the ActionScript library used to build extensions.
## Environment Data
Developers can use the CSXSInterface class to gather information about the environment in which the extension is running. The CSXSInterface class can access the HostEnvironment object through the getHostEnvironment() method to access useful information about the application including its name, version, and locale. The following sample code shows how to access the HostEnvironment information:
```
var result:SyncRequestResult = CSXSInterface.getInstance().getHostEnvironment();
var hostEnv:HostEnvironment;
if(SyncRequestResult.COMPLETE == result.status && result.data)
{
hostEnv = result.data as HostEnvironment;
}
```
The CSXSInterface class can access the SystemPath information using the getSystemPath() in order to obtain details about the APPLICATION, MY_DOCUMENTS, COMMON_FILES, USER_DATA, etc. The following sample code shows how to get the path for the USER_DATA folder:
```
var result:SyncRequestResult =
CSXSInterface.getInstance().getSystemPath(SystemPath.USER_DATA);
var appData:String;
if((SyncRequestResult.COMPLETE == result.status) && result.data)
{
appData = result.data;
}
```
## Important Settings - Flex and AIR Applications
### Turn Off History Management
ALL EXTENSIONS should turn off history management: `<mx:Application xmlns:mx="http://www.adobe.com/2006/mxml" historyManagementEnabled="false">`
Reason: The term 'history management' relates to the history of Flex apps running in the browser. To accomplish this, Flex apps in the browser are manipulating the URL. And this is done by communicating from AS3 with JavaScript through the ExternalInterface. JavaScript then manipulates the URL, and that is how deep linking and history manager is brought about.
### AIR Extensions - Turn off AutoVisible Flag
The autoVisible flag in the manifest is passed to the StageManager and the StageManager sets it on the mx:Window instance that it creates for the extension by using the 'visible' property of the mx:Window. In the case of mx:Application, only the autoVisible flag in the extension's manifest is used for this purpose. In the case of WindowedApplications, they can set themselves to visible right after the creation of their main window. The host applications receive two setStageProperty / visible events
* from the StageManager setting the window to invisible because of the autoVisible flag in the manifest
* from the WindowedApplication of the extension itself which sets the window to visible
Essentially, the mx:Window created by the StageManager and the mx:WindowedApplication of the extensions are manipulating the same underlying NativeWindow => setting the visible property of the mx:WindowedApplication overrides what the StageManager had set previously on the mx:Window.

#### WindowedApplication and CSXSWindowedApplication
WindowedApplication and CSXSWindowedApplication are deprecated. Flex's mx:WindowedApplication was meant for a single application (AIR) scenario and has issues when used in the CEP environment. In particular, it is the cause of significant memory leaks in the multi-application environment of StageManager. CSXSWindowedApplication was created as an easy means of trying to deal with this scenario in CS5. However, it was not a great solution. Extensions should instead base their application on CSExtension.

#### WindowedApplication and autoVisible
If you are using mx:WindowedApplication, set both autoVisible in the manifest and the visible property to the same value*. If you set the autoVisible flag to true (if you do not specify any value, it defaults to true), and only use the visible property (and set it to false), you will observe a flickering in the extension window for a short period of time.
##### New for CS 6
Additionally, if you set autoVisible to false, then you need to use the CSXSLibrary API:CSXSInterface.instance.requestStateChange(StateChangeEvent.WINDOW_SHOW, null) to make your extension visible. Your extension will not make itself visible by setting the visible property of the top-level application under this scenario. Extensions using, or moving to, Flex SDK 4.5 will have to use CSXS Library API call to make their extensions visible in this scenario. Extensions built with Flex SDK 3.3 or 3.4 and not making changes for CS 6 will not need to make a change.
### Reserved Names
The ExtensionList child element specifies the Host Id as one of the child elements to identify the specific host application.
Directory Structure: The CSXS extensions are saved in a common location which can be accessed by all the Creative Suite applications. This location varies by the platform and is listed below:
* Windows Vista - C:\Users\<user>\AppData\Roaming\Adobe\CEPServiceManager\extensions
* Mac OS X - /Users//Library/ApplicationSupport/Adobe/CEPServiceManager/extensions
<a name="locale"></a>
# Locale Information
In order to support localization, both the extension and the host application must provide locale information. The extension must provide the list of supported locales for both the License Locale and the Language Locale via the HostEnvironment. This is particularly important in cases where the extension has features for a specific locale. CEP expects the host application to provide the locale information as part of the environmental data.

`com.adobe.csxs.types.HostEnvironment` of the CSXS SWC currently has the `appLocale` property in place. CEP checks the License Locale of host application against supported locales declared in extensions locale list to determine if the extension is loadable for the host application.
## Supporting MENA locales
MENA stands for "Middle East and North Africa". Support needs to be provided for Arabic, Hebrew, and NA French languages. Products supporting these languages are: ID, PS, AI, DW and Acrobat.
With MENA, new locales have been added in CS6:

| Language | ISO Code |
| ----- | ----- |
| Arabic (Middle East Enabled English Arabic) | en_AE |
| Hebrew (Middle East Enabled English Hebrew) | en_IL |
| NA French | fr_MA |

If an extension needs to be loaded in host applications in MENA locales, MENA locales must be added to the supported locale list of the extension manifest file. For example:
```
<LocaleList>
    ...
    <Locale Code="en_AE"/>
    <Locale Code="en_IL"/>
    <Locale Code="fr_MA"/>
    ...
</LocaleList>
```
### Extension localization for MENA locales
Suppose your extension has this directory layout
```
Extension/
         |-xxx.swf
         |-csxs/
         |-locale/                                <-- Directory for localized resources
                 |-- message.properties           <-- The one to fallback to if no localized resources is provided for a locale
                 |-- fr_FR/
                 |        |- messages.properties
                 |-- en_GB/
                          |- messages.properties
```
When `CSXSInterface.instance.initResourceBundle()` or `CSInterface.instance.initResourceBundle()` is called, CEP uses the app UI locale (not app locale) reported by PP to load localized resources. If there is no localized resources for an app UI locale, for example fr_MA, then CEP will fall back to use message.properties located under the “locale” folder. With MENA feature, PPs map en_AE/en_IL to en_US and fr_MA to fr_FR for app UI locale. In this case, for en_AE and en_IL build of PP, en_US resources will be used if provided and for fr_MA build of PP, fr_FR resources will be used if provided. What extension developers need to do in this case is to provide en_US version of resources for en_AE/en_IL and fr_FR version of resources for fr_MA.