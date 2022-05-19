# Developing with YamlConfiguration

YamlConfiguration provides multiple features for use in java projects:
- Convenient methods to store and retrieve various common objects
- Ability to define, store, and retrieve custom objects
- Define key-value defaults in case a value is not set
- Configurations can be in-memory only, or saved to/loaded from Yaml files
- Define per-instance options to tweak the Configuration for the given use case

## Javadocs

You can find the Javadocs for YamlConfiguration [here](https://bspfsystems.org/docs/yamlconfiguration/), kindly hosted by [javadoc.io](https://javadoc.io/).

## Store / Retrieve Methods

YamlConfiguration provides a single method to store objects and multiple methods to retrieve common and custom objects.<br />
All data is stored in a `Map<String, Object>`, and all paths (keys) cannot be `null`. The values are allowed to be `null`.

**Storing Objects:**
- `#set(String, Object)`

**Retrieving Objects:**<br />
There are multiple methods to retrieve data from the configuration, including:
- `booleans`
- `ints`
- `Strings`
- `Lists`
- `Maps`
- and more...

Examples include:
- `#get(String)` returns an `Object`
- `#getBoolean(String)` returns a `boolean`
- `#getInt(String)` returns an `int`
- `#getObject(String, Class<T>)` returns an `Object` of type `T`

_Please Note: This is not an exhaustive list. Please check the Javadocs at the link at the top of the page for the full scope._

In addition to the examples above, there are methods to check if a value has been set at the specified path.<br />
There are also methods similar to the above, but a default value can be specified (different from the Configuration Defaults section below). The specified default value will be returned if no value has been set at the path, or if the returned `Object` is not compatible with the requested type. (Ex: if `#getBoolean(String, boolean)` internally returns an `int` for the requested path, the specified default `boolean` will be returned instead)

## Custom Object Serialization

YamlConfiguration provides support for serializing and deserializing custom objects via an interface and a serialization utility class.<br />
The interface has a `#serialize()` method that produces a `Map<String, Object>` that holds the data representing the serialized custom object, while the utility class has methods to deserialize a `Map<String, Object>` into the custom object. <br />
You can find more information in the Javadocs on the `ConfigurationSerializable` interface and the `ConfigurationSerialization` utility class.

## Configuration Defaults

_Please Note: This is different from the retrieval methods that specify a default value to return, such as `#getBoolean(String, boolean)`. This section focuses on global defaults that can be used in the instance a specified path is not set._

YamlConfiguration allows default values to be mapped to keys for use when values have not been set for any paths. This allows a configuration to have customizations from a potential default, but still retain the default values for use as needed.<br />
**Example:**
```
//////////////////////////////////////
// File named "default-config.yml": //
//////////////////////////////////////
load_data: true
auto_upgrade: false
use_version: "2.0"

///////////////////////////////////
// File named "prod-config.yml": //
///////////////////////////////////
                                 // "load_data" is missing
auto_upgrade: false
use_version: "3.0"

///////////////////////
// In the java code: //
///////////////////////
Configuration defaultConfig = YamlConfiguration.loadConfiguration(new File("default-config.yml"));
Configuration mainConfig = YamlConfiguration.loadConfiguration(new File("prod-config.yml"));
mainConfig.setDefaults(defaultConfig);

boolean loadData = mainConfig.getBoolean("load_data");       // This will return "true", even though the configuration
                                                             // item is missing from the production config file

boolean autoUpgrade = mainConfig.getBoolean("auto_upgrade"); // This will return "false" regardless, as both the
                                                             // default and actual configuration have that setting

String version = mainConfig.getString("use_version");        // This will return "3.0", but has "2.0" set as a default
```

## Configuration Persistence

YamlConfiguration has the ability to hold configurations in-memory only, or to read from/write to a file:
- For in-memory only Configurations, you can use `Configuration config = new MemoryConfiguration();`. A `MemoryConfiguration` is a full implementation of the `Configuration` interface (and therefore, the `ConfigurationSection` interface).
- For file-based Configurations, you can use `FileConfiguration config = new YamlConfiguration();`, as the abstract class `FileConfiguration` extends `MemoryConfiguration`, and `YamlConfiguration` provides the implementations defined in `FileConfiguration`.

For read/write operations, you can either use the instance methods defined in `FileConfiguration`, or you can use the static (and error suppressing) methods provided by `YamlConfiguration`. Please see the Javadocs for more information.

## Configuration Options

Configurations and their implementations have per-instance based options that can be set as needed for the particular instance. Each implementation has its own unique configuration items, as seen below:
- Configuration (interface):
  - Path separator: Used to separate ConfigurationSections, defaults to `.`
  - Copy defaults: Used to copy any defaults for the Configuration into the Configuration itself, defaults to `false`.
- MemoryConfiguration (in-memory implementation):
  - (No additional options)
- FileConfiguration (abstract file implementation):
  - Header: The comments that form the header at the beginning of the file, defaults to an empty `List<String>`.
  - Footer: The comments that form the footer at the end of the file, defaults to an empty `List<String>`.
  - Parse comments: Used to determine whether the comments in the file will be parsed, defaults to `true`.
- YamlConfiguration (full file implementation):
  - Indent: The number of spaces used for indenting configuration items, must be between 2 and 9 (inclusive), defaults to `2`.
  - Width: The number of characters a line can be before it gets split, must be between 8 and 1000 (inclusive), defaults to `80`.

## Other API Usages

This page is not an exhaustive list of YamlConfiguration's functionality; it is a general overview of the key components. Please see the Javadocs (linked near the top of the page) for the full details.
