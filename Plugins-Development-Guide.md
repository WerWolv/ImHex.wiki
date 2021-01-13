# Plugins
Plugins allow third parties to add, customize or improve existing features in ImHex. They are shared libraries (dll, so, etc.) that are loaded when ImHex is started.

Following things can be done through plugins currently:
- [Add custom windows](#custom-views)
- [Add new entries to the tools window](#tools-window-entries)
- [Add new settings entries](#settings)
- [Add new events for other plugins to listen to](#custom-events)
- [Add new commands to the command palette](#command-palette-commands)
- [Add new functions to the pattern language](#pattern-language-functions)
- [Add new entries to the data inspector](#data-inspector-entries)

To load a plugin, place it in the `plugins` folder next to the ImHex executable.

## Getting started
To start making a custom plugin, first of all take a look at the project found under `plugins/example`. 

### Main file

Every plugin must `#include <plugin.hpp>` to get access to all relevant functions and then define a `IMHEX_PLUGIN_SETUP` block. This block gets executed once when the plugin is loaded and should register all new features.

```cpp
#include <plugin.hpp>   // Needed for plugin functions

// Register your features here
IMHEX_PLUGIN_SETUP {
   // ...
}
```

## Content Registry
New features can easily be added through the content registry. 

### Custom Views
A view is a window (like the hex editor or the pattern language code window) that can be freely dragged around and contain any content needed.

```cpp
#include <plugin.hpp>

class ViewCustom : public View {
public:
    ViewCustom() : hex::View("Custom") {}
    ~ViewCustom() override {}

    void drawContent() override {
        // Call into ImGui here to draw your view
    }

    void drawMenu() override {
        // Create new menu entries here
    }
};

IMHEX_PLUGIN_SETUP {
    // Add ViewCustom to ImHex. This also creates a new entry in the View menu
    ContentRegistry::Views::add<ViewCustom>();
}
```

### Tools Window Entries
Tools are usually some small features that are not big enough to need their own window but still might be useful for people. The demangler or calculator are such features.

```cpp
#include <plugin.hpp>

IMHEX_PLUGIN_SETUP {
    ContentRegistry::Tools::add([] {
        // Call into ImHex here to create your new tools interface
        if (ImGui::CollapsingHeader("My tool")) {
           // ... 
        }
    });
}
```

### Settings
Settings are used to expose options to the user through the `Help -> Preferences` interface. They are saved to a json file when ImHex closes and loaded from there again when ImHex starts.

```cpp
#include <plugin.hpp>

IMHEX_PLUGIN_SETUP {
    ContentRegistry::Settings::add("My Category", "My Setting", "Default Value" /* or an integer */, [](auto &json) {
        // This function gets called when the settings interface is drawn. Draw your interface with ImGui here
        // When a setting is changed, write the new value to the json parameter. Or read from it to get the current value
        // If no entry in the settings json is available yet, the default value will be written to it. This may be a string or an int
        // Return true if the setting was changed, otherwise return false

        bool checkboxValue = json;
        if (ImGui::CheckBox("##checkbox", &checkboxValue)) {
           json = checkboxValue;
           return true;
        }
        
        return false;
    });
}
```

### Events
Custom events may be used to communicate between different parts of the plugin or between entirely different plugins.
`ContentRegistry::Events::get()` maps a provided unique string to an Event ID. This way many different plugins may create events and use them simultaneously.

```cpp
    // Subscribe to your new event
    View::subscribeEvent(ContentRegistry::Events::get("MyPlugin::MyEvent"), [](auto userData) {
        // Handle your event here
    });

    // Post your new event
    View::postEvent(ContentRegistry::Events::get("MyPlugin::MyEvent"), nullptr);
```

### Command Palette Commands
The command palette is a text input driven quick menu that can be brought up by pressing `SHIFT + CTRL + P`. Its intention is to provide access to often used functions directly through easy to remember shortcut keywords.

```cpp
#include <plugin.hpp>

IMHEX_PLUGIN_SETUP {
    ContentRegistry::CommandPaletteCommands::add(ContentRegistry::CommandPaletteCommands::Type::SymbolCommand, "%", "Single character command",
        [](std::string input) {
            // Handle any parameters here. Input is whatever the user typed in stripped of the % here
        });

    ContentRegistry::CommandPaletteCommands::add(ContentRegistry::CommandPaletteCommands::Type::SymbolCommand, "/command", "Keyword command",
        [](std::string input) {
            // Handle any parameters here. Input is whatever the user typed in stripped of the /command prefix and the space following it
        });
}
```

### Pattern Language Functions
Pattern language functions are functions like `assert` or `findSequence` that can be used to call C++ code from the pattern language. They can extend the language freely through this interface.

```cpp
#include <plugin.hpp>

IMHEX_PLUGIN_SETUP {
    // myFunc is the name under which the function will be used in the language
    // The second parameter shows how many parameters the function needs. this can be one of 'UnlimitedParameters',
    // 'MoreParametersThan | (number)', 'LessParametersThan | (number)', 'NoParameters'. These should be self explainatory
    ContentRegistry::PatternLanguageFunctions::add("myFunc", ContentRegistry::PatternLanguageFunctions::MoreParametersThan | 1,
        [this](auto params) {
            // Handle the function call here. 'params' is a list of all parameter ASTNodes passed in.

            // Return a new ASTNodeIntegerLiteral to return an int, a new ASTNodeStringLiteral to return a string or nullptr to return nothing
            return nullptr;
        });
}
```

### Data Inspector entries
The data inspector is a view that shows decoded information about the currently selected data. This can be extended to show more decoded values

```cpp
#include <plugin.hpp>

IMHEX_PLUGIN_SETUP {
    ContentRegistry::DataInspector::add("My Type", sizeof(MyType), [](auto buffer, auto endian, auto style) {
        // Calculate and create the data to display here. This function will only be executed when the inspector is invalidated (e.g by moving the cursor)
        // buffer is a vector containing enough bytes to fit your type
        // endian is the currently selected endianess
        // style is the currently selected display style (decimal, hexadecimal, octal)
        auto &myType = *reinterpret_cast<MyType*>(buffer.data());
        auto value = myTypeToString(myType);

        // Return a function here that will be called to draw the entry. Keep all calculations out of here. They should be done before
        // and just passed into here.
        return [value] { ImGui::TextUnformatted(value.c_str()); };
    });
}
```