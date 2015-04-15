This cookbook is a step by step guide and tips for creating CEP 4.0 Flash Extensions/Services for Creative Suite CC applications.

* [CEP Extensions](#cep_extensions)
* [Types and Examples](#types_and_examples)
* [Porting to CEP 4.0](#porting)
* [Development](#development)
* [Locale information](#locale)
* [Preferences](#preferences)
* [Extensions creating secondary windows](#secondary_windows)
* [Extensions visible at start-up](#visible_startup)
* [CEP events](#events)
* [Extension Manifest](#manifest)
* [Using Capability Based Features in an Extension](#capabilities)
* [Keep extension theme color in sync with host application](#theme)
* [High DPI support](#retina)
* [Logging and Debugging](#logging_debugging)
* [Building, packaging and updating](#package)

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
<a name="preferences"></a>
# Preferences
## Network Preferences
The NetworkPreferences class of the CSXS Library belongs to the `com.adobe.csxs.types package` and is responsible for handling all preferences for an extension to be online. It has five properties: adminOnlinePreference, isAppActivated, isAppOnline, userOnlinePreference, and, overallOnlinePreference.
## flash.data.EncryptedLocalStore
AIR provides an EncryptedLocalStore API (http://www.adobe.com/devnet/air/ajax/articles/encrypted_local_store.html) that can be used to store and retrieve preferences. However please note that this is non-functional in a 64 bit environment.
## Encrypted SQLite Database
AIR also supports the use of encrypted SQLite Databases. Therefore, to overcome the 64 bit issue that EncryptedLocaleStore (ELS), clients can manage preferences through a SQLite database. See the AIR Encrypted SQLite Database cookbook (http://cookbooks.adobe.com/post_AIR_Encrypted_SQLite_Database-16250.html) for further guidance.

Please note one security concern; this method requires you to provide an encrypted key when connecting to the DB, this will more than likely be hardcoded in the extension's source code.
### adminOnlinePreference
This is a plist/registry setting which can be used by the administrator to disable online access. An admin can create a com.adobe.CSXSPreferences.plist file in the system space (note CSXSPreferences without the "2"). This can be set to prevent CS4, CS5, CS5.5, CS6, CC, and all preceding versions from going online. This will be the "Admin" online preference.
### isAppOnline
This flag setting reflects whether the application is online or not.
### overallOnlinePreference
overallOnlinePreference = adminOnlinePreference && isAppOnline && CSXSInterface.canGoOnline()
adminOnlinePreference is retrieved from plist/registry by CEP. isAppOnline is passed in by the host application during the call to setup CEP or later as a PlugPlugNotifyStateChange() call. CSXSInterface.canGoOnline() value is obtained from the PP to ensure that the user is allowed to go online.
<a name="secondary_windows"></a>
# Extensions Creating Secondary Windows
If an extension opens secondary windows with AIR APIs during its lifetime, it is responsible for closing these windows in the close event handler of the main extension window.
<a name="visible_startup"></a>
# Extensions Visible at Start-Up
If you want the extension to become visible rather than being shown right away on startup, invoke the final "set visible = true" call in a "callLater" method in ActionScript.
<a name="events"></a>
# CEP Events
## Handling Window State Change Events - Extensions
When a window in which an extension is loaded changes state, an event is fired. This event contains data related to the new skin information. Some of the window events are:
* WINDOW_OPEN
* WINDOW_CLOSE
* WINDOW_RESIZE
* WINDOW_SHOW
* WINDOW_HIDE

The CSXSInterface is responsible for dispatching the StateChangeEvent to the extension when the state has been modified externally. A Flex extension should call CSXSInterface.requestStateChange() if it wants to change the state of its window. An AIR Extension can directly use the respective AIR APIs and events.
<a name="manifest"></a>
# Extension Manifest
manifest.xml: The manifest.xml file is required for every extension and provides the necessary information to the Service Manager to configure a CEP extension. ExtensionManifest is the root element of the manifest.xml file. Extensions, ExtensionList, and DispatchList are the three child elements of the ExtensionManifest root element.
<a name="capabilities"></a>
# Using Capability Based Features in an Extension
## Capability based Feature Support
From version 3.0 (CS6), CEP started to support capability based features. This section provides instructions for extension developers on using the capability based feature.
### Capability Based Approach
CEP 3.0 introduced a capability based feature concept into CSXS library. An application can choose to support or not support a capability based feature. Extension developers can test the application's capability for supporting a feature before using it, or catch `com.adobe.csxs.error.NotSupportedError` to know if a feature is supported.
In CSXS library, there is a class `com.adobe.csxs.types.HostCapabilities`.
* Each capability name is string.
* Function has() is used to check if host application supports a capability or not.
```
/**
 * Stores capability information of the environment in which the extension is loaded.
 */
public class HostCapabilities
{
    //---------- capability names ----------

    /**
     * True if current host application supports extended panel menu, including
     * <ul>
     * <li>sub menu</li>
     * <li>enable/disable, check/uncheck panel menu items</li>
     * <li>Update (enable/disable, check/uncheck) panel menu items</li>
     * </ul>
     * @see CSInterface.panelMenu
     * @see CSInterface.updatePanelMenuItem
     */
    public static var EXTENDED_PANEL_MENU : String = "EXTENDED_PANEL_MENU";

    // ...

    /**
     * Check whether a capability is supported by current host application.
     * @param capabilityName Capability Name
     * @return true - support; false - not support
     */
    public function has(capabilityName:String):Boolean
    {
        // ...
    }

    // ...
}
```
Extensions can use `HostCapabilities.has()` to check if host application supports a capability before using related APIs.
```
if (CSInterface.instance.hostCapabilities.has(HostCapabilities.EXTENDED_PANEL_MENU))
{
    // Host application supports capability EXTENDED_PANEL_MENU, I can use related APIs.
}
else
{
    // Host application does NOT support capability EXTENDED_PANEL_MENU.
}
```
Extension can also call related APIs and catch `com.adobe.csxs.error.NotSupportedError`.
```
try
{
    // Call a API related to capability EXTENDED_PANEL_MENU.
    // It works well if host application supports capability EXTENDED_PANEL_MENU,
    // or throws NotSupportedError otherwise.
}
catch(e:NotSupportedError)
{
    // e.toString() gives
    // NotSupportedError: Capability EXTENDED_PANEL_MENU is not supported by host applicatoin.
}
```
Continuing with the example of the "extended panel menu" capability.
### Capability EXTENDED_PANEL_MENU
Functionalities of this capability
* sub menu
* enable/disable, check/uncheck panel menu items
* update (enable/disable, check/uncheck) panel menu items
APIs related to this capability
* com.adobe.csxs.core.CSInterface.panelMenu(value:XML):void
* com.adobe.csxs.core.CSInterface.updatePanelMenuItem(menuItemLabel:String, enabled:Boolean, checked:Boolean):void
* com.adobe.csxs.core.CSXSInterface.setPanelMenu(xmlMenu:XML):SyncRequestResult (Deprecated since 3.0. Please use CSInterface.panelMenu)

#### com.adobe.csxs.core.CSInterface.panelMenu(value:XML):void
Without this capability, `CSInterface.panelMenu`, as well as `CSXSInterface.setPanelMenu`, only supports one level of menu items in panel flyout menu.
```
<Menu>
    <MenuItem Id="menuItemId1" Label="myItem1"/>
    <MenuItem Label="myItem2"/>
    <MenuItem Label="---"/>
    <MenuItem Label="myItem3"/>
</Menu>
```
With this capability, `CSInterface.panelMenu`, as well as `CSXSInterface.setPanelMenu`, supports sub menu items, and two new properties - Enabled, Checked.
```
<Menu>
    <MenuItem Id="menuItemId1" Label="myItem1" Enabled="true" Checked="false"/>
        <MenuItem Label="myItem2">
            <MenuItem Label="myItem2_1">
                <MenuItem Label="myItem2_1_1"/>
                <MenuItem Label="myItem2_1_2"/>
                <MenuItem Label="---"/>
                <MenuItem Label="myItem2_1_3"/>
            </MenuItem>
        </MenuItem>
    <MenuItem Label="---"/>
    <MenuItem Label="myItem3"/>
</Menu>
```
#### com.adobe.csxs.core.CSInterface.updatePanelMenuItem(menuItemLabel:String, enabled:Boolean, checked:Boolean):void
This API works only when host application supports EXTENDED_PANEL_MENU capability.
```
if (CSInterface.instance.hostCapabilities.has(HostCapabilities.EXTENDED_PANEL_MENU))
{
    CSInterface.instance.updatePanelMenuItem("menuItemId1", true, true);
}
```
or
```
try
{
    CSInterface.instance.updatePanelMenuItem("menuItemId1", true, true);
}
catch(e:NotSupportedError)
{
    // Capability EXTENDED_PANEL_MENU is not supported by host applicatoin.
}
```
### Capability EXTENDED_PANEL_ICONS
With this capability, extension developers can use different panel icons for different host application theme colors. For example, use dark icons for dark theme color, and light icons for light theme color.
#### What to do if extension wants to use extended panel icons
New icons are supported from extension mafifest version 3.0. Make sure in your manifest.xml, set extension mafifest version to 3.0.
Set path for all icons you want to use. All these icons are optional.
```
    <?xml version="1.0" encoding="UTF-8"?>
    <ExtensionManifest Version="3.0" ...other properties... ">

        <Icons>
        <Icon Type="Normal">./TeEx_CS_API_23x23_N.png</Icon>
        <Icon Type="RollOver">./TeEx_CS_API_23x23_R.png</Icon>
        <Icon Type="DarkNormal">./TeEx_CS_API_23x23_DN.png</Icon>
        <Icon Type="DarkRollOver">./TeEx_CS_API_23x23_DR.png</Icon>
        </Icons>

    </ExtensionManifest>
```
#### Host application will use these icons in this way
Normal and RollOver icon will be used for light theme. DarkNormal and DarkRollOver icon will be added for dark theme. Disabled icon is never used.
Here are the rules to use these icons.
* If both Normal and DarkNormal are provided, Normal should be used for light theme, and DarkNormal should be used for dark theme.
* If only one of Normal or DarkNormal is provided, it should be used for all themes.
* If no icon is provided, host application should use a default icon.
* Host application can use RollOver and DarkRollOver for rollover state, or use its own way of rollover.

Here is a demonstration.
```
| light theme -------> dark theme |
|     Normal     |   DarkNormal   |
|            Normal               |
|          DarkNormal             |
| host application's default icon |
```
<a name="theme"></a>
# Keep extension theme color in sync with host application
Beginning from CS6, point products like Photoshop, Illustrator and Premiere Pro support changing theme colors. To make extensions look well integrated with these host applications, CEP provides functionality to keep extension color theme in sync with host application theme color automatically. In addition to this, extension can also fine tune colors for specific Flex UI components.
## API changes introduced by this functionality
### com.adobe.csxs.types.AppSkinInfo
Four new pairs of property getters and setters were added in CS6
```
public function get focusRingColor():UIColor
public function set focusRingColor(value:UIColor):void

public function get fontColor():UIColor
public function set fontColor(value:UIColor):void

public function get symbolColor():UIColor
public function set symbolColor(value:UIColor):void

public function get contentBackgroundColor():UIColor
public function set contentBackgroundColor(value:UIColor):void
```
These properties are not reported by host application. Instead, they are inferred from the `panelBackgroundColor`.

### com.adobe.csxs.core.CSInterface.autoThemeColorChange
This boolean property is for enabling/disabling the automatic theme color change functionality. It is false by default. To enable the functionality, use the code below:
```
CSInterface.instance.autoThemeColorChange = true;
```
If this property is set to true, it will immediately change the global theme colors of your extension to match the theme color of host application. Most of the global theme colors of your extension you set previousely will get overriden. This happens as well every time the theme colors of host application change.

It is recommended to add this code to the creationComplete handler of your extension so your extension can have the same color theme as the host application immediately after it has been loaded.

### com.adobe.csxs.core.CSInterface.preThemeColorChange
This callback function will be called after host application theme color changes and before extension UI style changes accordingly. An AppSkinInfo object is passed to this callback function. Extension can override global color properties by altering the properties in this passed in AppSkinInfo object.
```
CSInterface.instance.preThemeColorChange = preThemeColorChange;
public function preThemeColorChange(appSkinInfo:AppSkinInfo):void
{	
	var focusRingColorRGB:RGBColor = new RGBColor(0xff, 0xff, 0xff);
	var focusRingColor:UIColor = new UIColor(ColorType.RGB, AntiAliasLevel.NONE, focusRingColorRGB);
	// Change the focus ring color of all the Spark components
	appSkinInfo.focusRingColor = focusRingColor;
}
```
### com.adobe.csxs.core.CSInterface.postThemeColorChange
This callback function will be called after host application theme color and extension UI style change. It gives extensions ability to override color properties for specific flex components, for example, a specific button or all the buttons.
```
CSInterface.instance.postThemeColorChange = postThemeColorChange;		 
public function postThemeColorChange():void
{
	var styleManager:IStyleManager2 = FlexGlobals.topLevelApplication.styleManager;
	var buttonCSS:CSSStyleDeclaration = styleManager.getStyleDeclaration("spark.components.Button");
	// Change the focus ring color of all the buttons
	buttonCSS.setStyle("focusColor", 0xFFFFFF);	
}
```
### Impact on existing extensions
There is no impact on existing extensions.
### Known limitations
Only Spark Flex components are supported.
<a name="retina"></a>
# High DPI Support on Mac Retina Display
CEP supports High DPI on Mac Retina Display.

In order to know whether the extension panel/dialog is shown on a High DPI display, use `CSInterface.getHiDPIMode()`. Here is sample code.
```
if (this.parentApplication is CSExtension)
{  
    var csExtension:CSExtension = this.parentApplication as CSExtension;
    var scaleFactor:int = CSInterface.instance.getHiDPIMode(csExtension.nativeWindow);
}
```
<a name="logging_debugging"></a>
# Logging and Debugging
## Debugging Unsigned Extensions
If you are the midst of development and are not using CS Extension Builder for debug workflows and want to bypass the need to sign your extensions, you can add a preference to csxs.4.plist to enable your extensions to be displayed in the host applications.

Edit the CSXS preference properties file, located at:
Mac: /Users/<username>/Library/Preferences/com.adobe.CSXS.4.plist
Win: regedit>HKEY_CURRENT_USER>Software>Adobe>CSXS.4

to include a new entry PlayerDebugMode with the value of 1 which enables debug extensions to be displayed in the host applications.
## Where are the Log Files?
### PlugPlug Logs
Log files with useful debug information are created for each of the applications supporting CSXS extensions. These files are generated with the naming convention as csxs*versionNumber*-<HostID>.log. For Illustrator, the log file is csxs3-ILST.log. The platform-specific locations for the log files are as follows:

Win XP: C:\Documents and Settings\<user>\Local Settings\Temp
Win Vista: C:\Users\<username>[AppData]\Local\Temp
Mac OS X: /Users/<username>/Library/Logs/CSXS

Logging levels can be modified as per the following levels:

    0 - Off (No logs are generated)
    1 - Error (the default logging value)
    2 - Warn
    3 - Info
    4 - Debug
    5 - Trace
    6 - All

The LogLevel key can be updated at the following location (The application should be restarted for the log level changes to take effect):

Win: HKEY_CURRENT_USER/Software/Adobe/CSXS4Preferences (from the Registry Editor)
Mac OS X: /Users/<username>/Library/Preferences/com.adobe.CSXS4Preferences.plist

### ServiceManager Logs

To enable logging in ServiceManager and Vulcan edit the StartupOptions.xml file:
Mac OS X: /Library/Application Support/Adobe/CS7ServiceManager/configuration
Win: C:\Program Files\Common Files\Adobe\CS7ServiceManager\configuration

In the StartupOptions.xml file add to the element systemProperties
```
<vcentry key="loglevel">
  <vcint>6</vcint>
</vcentry>
```
Log files are placed under the following directory:

    Mac: /Users/<username>/Library/Application Support/Adobe/CS7ServiceManager/logs/
    Win: C:\Users\<username>\AppData\Roaming\Adobe\CS7ServiceManager\logs\
<a name="package"></a>
# Building, Packaging and Updating
## Packaging
CEP Extensions should be packaged into a .ZXP format file and be code-signed.
### Code Signing CEP Extensions
Code Signing is a security requirement to prevent fraud extensions being installed. Code Signing is required in CEP 3.0 and CEP 4.0. Extension developers are required to sign the application packages (.zip/.zxp).
## Deploying
Extension Manager: The Extension Manager can be used to pack, install and manage CEP Extensions in the Creative Suite applications and can also be used to submit the extensions on the Adobe Exchange website. The Extension Manager is available as part of the Creative Suite installation, but can be installed as a stand-alone program also. You must use version 2.1 or later for installing CEP  extensions.

Installers: An extension's installation file is an XML file with a .mxi extension which has macromedia-extension as the root element. name, version, type, and, requires-restart are the attributes of the root element. After creating the .mxi file, open the Extension Manager, click on the Install option, browse to the location of the saved .mxi file, click Open to start the installation process, and, finally accept the disclaimer to complete the installation process.

## Extension Install Location
In an effort for CC extensions to not interfere with previous versions, the CC extensions would have a separate install location as follows:
Mac:
    System location: /Library/Application Support/Adobe/CEPServiceManager4/
    User local: /Users/<username>/Library/Application Support/Adobe/CEPServiceManager/

Win:
    System location: C:\Program Files\Common Files\Adobe\CEPServiceManager4
    User local: C:\Users\<username>\AppData\Roaming\Adobe\CEPServiceManager4\extensions