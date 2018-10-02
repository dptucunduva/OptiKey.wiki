# Table of Contents

* [About Plugins](#about-plugins)
* [Configuration](#configuration)
  * [Dynamic Keyboard PluginKey](#dynamic-keyboard-pluginkey)
* [Built-in Plugins](#built-in-plugins) 
  * [HTTP Call Plugin](#http-call-plugin)
  * [External Program Plugin](#external-program-plugin)
* [Writing your own Plugin](#writing-your-own-plugin)
  * [Setting Up](#setting-up)
  * [Coding](#coding)
  * [Installing](#installing)

# About Plugins

If you want to add a new functionality to OptiKey, integrate with an external system or even interact with an IoT enabled appliance in your home, plugins are the way to do it. By using plugins and dynamic keyboards, you can add keys that will interact with elements outside OptiKey core and, if want to write your own code, do whatever you feel like.

# Configuration

There is not much regarding plugins configuration. They are pretty straightforward and everything that you need is configured using Dynamic Keyboards. Please check [Plugin management](https://github.com/dptucunduva/OptiKey/wiki/Plugin-Management) if you want more information.

# Dynamic Keyboard PluginKey

The way to enable your plugin into OptiKey is to add it as a *Dynamic Keyboard PluginKey*. Here you have a sample configuration for *External Program Plugin*:

```
<PluginKey>
	<Label>Notepad</Label>
	<Row>6</Row>
	<Col>2</Col>
    <Height>1</Height>
    <Width>2</Width>
    <Plugin>ExternalProgram</Plugin>
	<Method>RUN</Method>
	<Arguments>
	  <Argument>
		<Name>command</Name>
		<Value>notepad.exe</Value>
	  </Argument>
	</Arguments>
</PluginKey>
```

A *PluginKey* will have the same basic attributes as other dynamic keyboard keys, like *Row*, *Col*, *Height*, *Width* and *Label*/*Symbol*. The properties that are *PluginKey* exclusive are:

 * *Plugin*: This is the unique identifier of the plugin within OptiKey. You can find it in plugin sample configuration in management screen.
 * *Method*: The plugin method that will be called when this key is pressed.
 * *Arguments*: Each method has a list of arguments that will be passed to the method when calling it. Each *Argument* node has two attributes:
   * *Name*: The name of the argument. You must use the same name as defined in plugin documentation, available at Plugin Management.
   * *Value*: You can set a fixed value - like "notepad.exe" - or you can use the macro *$scratchpadText* to get the value from OptiKey scratchpad (i.e., the text that is written in OptiKey)

Please notice that not all arguments are required and some of them have default values. If an argument is not required or the default value works for you, you do not need to add it to argument list.

More information on Dynamic Keyboards can be found at [Dynamic Keyboards Page](https://github.com/dptucunduva/OptiKey/wiki/Creating-and-Using-Dynamic-Keyboards)

# Built-in Plugins

OptiKey comes with a few built-in plugins. They provide basic features that enable you to integrate with external windows applications and HTTP based APIs.

## External Program Plugin

This plugin will call a windows application. It basically runs the command that you provide as a method argument as if we were typing it in a command prompt. Despite being way simple, this plugin is pretty useful if you want to start other applications directly from a key press, instead of having to use *double click* key in OptiKey keyboard. 

Let's assume that you want to start *Skype* in order to chat with a friend. That would be a simple configuration:

```
<PluginKey>
	<Label>Skype</Label>
	<Row>6</Row>
	<Col>2</Col>
    <Height>1</Height>
    <Width>2</Width>
    <Plugin>ExternalProgram</Plugin>
	<Method>RUN</Method>
	<Arguments>
	  <Argument>
		<Name>command</Name>
		<Value>"C:\Program Files (x86)\Microsoft\Skype for Desktop\Skype.exe"</Value>
	  </Argument>
	</Arguments>
</PluginKey>
```

Adding this *PluginKey* to a dynamic keyboard will run skype when the user presses this key.

You can find detailed description of the method and its arguments in OptiKey Plugin management screen.

## HTTP Call Plugin

This plugin will call a HTTP or HTTPS URI when the key is pressed. A common use case of this plugin is to integrate with an IoT enabled device, like a home automation system. This plugin has two methods, *GET* and *POST*, which call a HTTP/HTTPS endpoint using the respective HTTP verb.

Let's assume that you have a home automation system that changes the channels of your TV through a HTTP call. A possible configuration for this plugin key would be:

```
<PluginKey>
	<Label>Footbal TV</Label>
	<Row>2</Row>
	<Col>2</Col>
	<Plugin>HttpCall</Plugin>
	<Method>GET</Method>
	<Arguments>
	  <Argument>
		<Name>uri</Name>
		<Value>http://myhomeautomationuri/channel/567</Value>
	  </Argument>
	  <Argument>
		<Name>timeout</Name>
		<Value>1000</Value>
	  </Argument>
	</Arguments>
</PluginKey>
```

When the user presses the key *Footbal TV*, the plugin will place a GET HTTP call to the address *http://myhomeautomationuri/channel/567* and wait up to 1000 ms for a response. Assuming that *http://myhomeautomationuri/channel* is your home automation system API address and *567* is the channel that you want to watch, when the key is pressed this command is sent to your home automation system and the channel will be switched to *567*.

However, if your home automation is a little more elaborated and requires an authentication token and uses *POST* HTTP verb in order to get commands, another configuration would be:

```
<PluginKey>
	<Label>Footbal TV</Label>
	<Row>2</Row>
	<Col>2</Col>
	<Plugin>HttpCall</Plugin>
	<Method>POST</Method>
	<Arguments>
	  <Argument>
		<Name>uri</Name>
		<Value>http://myhomeautomationuri/bedroomTV</Value>
	  </Argument>
	  <Argument>
		<Name>contentType</Name>
		<Value>application/json; charset=utf-8</Value>
	  </Argument>
	  <Argument>
		<Name>authorization</Name>
		<Value>Bearer aa375135-a465-4437-a0e9-62775c7e708a</Value>
	  </Argument>
	  <Argument>
		<Name>payload</Name>
		<Value>{"channel":567}</Value>
	  </Argument>
    </Arguments>
</PluginKey>
```

This will trigger a *POST* HTTP Call with the payload *{"channel":567}* and the header *Authorization: Bearer aa375135-a465-4437-a0e9-62775c7e708a* to your home automation system. 

You can find detailed description of both methods and all their arguments in OptiKey Plugin management screen.

# Writing your own Plugin

This section focus on developing your own plugin. You do not have to be a skilled programmer, as writting a plugin is not a complicated task. Basic knowledge of .NET is more than enough.

## Setting Up

What you need to have installed in your computer:
 * Visual Studio. In this documentation, I am using *Visual Studio Community 2017 version 15.5.2*.
 * .NET framework version *4.6*.
 * OptiKey version *2.17.0* or newer.

 In order to debug easily your plugin, it is recommended to checkout also OptiKey source files and start it in debug mode as well. However, it is not mandatory. You can configure Visual Studio to start an already installed version of OptiKey and debug your code.

## Coding

Open Visual Studio and create a new solution and project. Your project should be a *Class Library (.NET Framework)* project type. In this example, I am creating a new project called *MyPlugin* in a new solution called *MyPlugins*.

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Create_Project.png" />

After creating your project, go to *Project Properties* screen and ensure that the Target Framework is *.NET 4.6* and that the Default Namespace is *JuliusSweetland.OptiKey.\**, where \* is anything you want. The important thing is that the namespace starts with \* as OptiKey plugin engine uses the assembly namespace in order to find available plugins. In this example, we will be using *JuliusSweetland.OptiKey.MyPlugins*

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Setup_Project.png" />

Ok, now that the basic project setup is done, let's create a new class. Let's name it *MyPlugin*:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Create_Class.png" />

As you can see, this class already has the required namespace prefix *JuliusSweetland.OptiKey.*:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Class_Namespace.png" />

Now, it is just a matter of coding your method. Make it public, with no return value and getting only *string* parameter types (as many as you want). In this example, I've coded a simple method that opens the default browser and searches youtube for a video:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Class_Coding.png" />

Least but not last, we have to tell OptiKey that this is a plugin, which methods it export, its arguments, etc. To do so, we must create a *metadata XML file* that will tell everything OptiKey needs to know. If you want to publish a plugin to the community, I strongly advise you to write a detailed documentation, with samples. Remember that anyone can use this anywere in the world. Create a *Resources* folder and create a file named *metadata.xml*:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Metadata_Create.png" />

Now, write the metadata file, describing what is the plugin. I recommend that you take the metadata file from built in plugins (you can find it [here](https://github.com/dptucunduva/OptiKey/blob/extensibility/src/JuliusSweetland.OptiKey.StandardPlugins/Resources/metadata.xml)) and change it. Notice that we can define as many plugins as we want in a single metadata file. In our youtube example here, a valid *metadata.xml* file would be:

```
<?xml version="1.0" encoding="utf-8" ?>
<Plugins>
  <Plugin>
    <Id>YoutubeSearch</Id>
    <Impl>JuliusSweetland.OptiKey.MyPlugins.MyPlugin</Impl>
    <Name>Youtube search plugin</Name>
    <Description>This is a plugin that searches for a video in youtube.</Description>
    <Methods>
      <Method>
        <Name>SearchYoutube</Name>
        <Description>Searches youtube for a video</Description>
        <Arguments>
          <Argument>
            <Name>search</Name>
            <Description>Term that will be used to search youtube for videos. You can use "$scratchpadText" as parameter value to search youtube for what is written in OptiKey scratchpad.</Description>
            <Sample>$scratchpadText</Sample>
            <Required>true</Required>
          </Argument>
        </Arguments>
        <SampleConfig>
          <![CDATA[<PluginKey>
	<Label>Youtube</Label>
	<Row>6</Row>
	<Col>2</Col>
	<Plugin>YoutubeSearch</Plugin>
	<Method>SearchYoutube</Method>
	<Arguments>
	  <Argument>
		<Name>search</Name>
		<Value>$scratchpadText</Value>
	  </Argument>
	</Arguments>
</PluginKey>]]>
        </SampleConfig>
      </Method>
    </Methods>
  </Plugin>
</Plugins>
```

Ok, we have written our plugin metadata with all the information that we think is relevant. Now there is just a few more tweaks in order to package correctly our plugin DLL.

Click on *metadata.xml* file and change *Build Action* in file properties to *Embedded Resource*:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Metadata_Setup.png" />

We need to add this newly created metadata file to our project as a *Resource*. Just go to project properties, select *Resources* tab on the left, click on *create a default resources file* and then drag *metadata.xml* file into the screen. Change the access modifier in the combobox to *Public*. You will see a screen like that:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Metadata_Resources.png" />

That means that the *metadata.xml* resource was successfully added to your project. That's it! Finally, we can install and test our plugin.

## Installing and testing

We have two options here. One is to copy the plugin DLL file to OptiKey default plugin directory. You can find that default directory in OptiKey plugin management screen. Other way is to change this directory to your plugin build directory. Unfortunately, every time you rebuild your plugin, you need to restart OptiKey in order to load the new version - this is an improvement on the top of the list for future releases.

Whatever you choose to do, when you start OptiKey and go to the Plugin Management Screen, you will see *Youtube Search Plugin* in the list:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Management_Screen.png" />

Now, all you have to do is add this plugin to a Dynamic Keyboard and test it! Just add the following snippet to *BigHackerKeyboard* (replace a previously existing key in the same column and line) or to any dynamic keyboard you want:

```
<PluginKey>
	<Label>Youtube</Label>
	<Row>6</Row>
	<Col>2</Col>
	<Plugin>YoutubeSearch</Plugin>
	<Method>SearchYoutube</Method>
	<Arguments>
	  <Argument>
		<Name>search</Name>
		<Value>$scratchpadText</Value>
	  </Argument>
	</Arguments>
</PluginKey>
```

Start OptiKey, type something in the keyboard, press *YOUTUBE* key and the browser should pop-up with a youtube search result, just like this one:

<img src="https://github.com/dptucunduva/OptiKey/blob/gh-pages/images/Plugins_Coding_Running.png" />
