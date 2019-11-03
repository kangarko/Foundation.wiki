By default, we include SimpleSettings class that will make it easy for you to create your own settings file. This class extends YamlStaticConfig class and includes automatic versioning of your settings as well as other functions.

It is not necessary to use this class if you want to create your plugin with Foundation.

**Classes we discuss in this article**:
* [SimpleSettings.java](https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/settings/SimpleSettings.java)
* [YamlStaticConfig.java](https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/settings/YamlStaticConfig.java)
* [YamlConfig.java](https://github.com/kangarko/Foundation/blob/master/src/main/java/org/mineacademy/fo/settings/YamlConfig.java) (indirectly)

## Custom name of settings.yml
By default, we name the configuration file 'settings.yml'. If you want to change this, override the "getSettingsFileName" non-static method in your class extending SimpleSettings and return a fully qualified name, such as "commands.yml".

## Multiple settings classes
You can only have one class extending SimpleSettings. To create more static settings classes, you have to make them extend YamlStaticConfig directly which is done for you in SimpleSettings. Then just override the load() method and call createFileAndLoad method with your desired file name.

Keep in mind however, you will not have access to the extended features of SimpleSettings such as automatic versioning and more.

Here is an example:

![a](https://i.imgur.com/MIfEKwx.png)