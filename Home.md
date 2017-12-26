# OptionTree (Extended)

## Introduction

OptionTree (Extended) is an extended version of the original WordPress options framework developed by Derek, OptionTree. The project has already grown to quite a mature Framework with time, but it doesn't seem to be updated more often. Before taking this Extended version development in hand, I checked Redux Framework too. The framework is nice and supports many useful control types. It's easy to use and takes less code to create options pages. However, the Metabox support is paid. This required me to use separate Metabox framework or pay the fees for Redux full version. 

For some of my themes, I used CMB for Metaboxes and Redux for Theme Options. But that added quite of a lot of dependency. CMB supports Theme Options Pages and are worth to consider if you want to have Front End Forms as well. But the end result didn't look professional and couldn't satisfy me. I checked OptionTree and loved it, but some of my friends faced problems while getting their Premium theme through at ThemeForest. The ThemeForest guys commented that they are using far too old Framework. Sadly, there are not much updates on OptionTree. I could sense the potential in OptionTree and I could easily follow the code structure too. So, finally I decided to take this framework in hand and see if I can improve it as well as keep it updated with the updates of WordPress Framework.

## Objectives and Road-map

**Theme Mode vs. Plugin Mode**

First, although OptionTree supports both Theme as well as Plugin Mode, I'm more interested to confine my test cases for Theme Mode only. It doesn't mean that the OptionTree (Extended) won't work in Plugin Mode; but I wish to provide complete support for the use of this framework in Theme Mode. There was a debate on this, but I think Developers can easily push the Updates for their Themes if they update the OptionTree (Extended) in sync with this repository. Not all updates are required for every theme, so I feel using this framework in Theme mode offers flexibility to the Developer to skip the update if not much of any use for his/her project.

**New Field Types**

I'm aiming at adding more useful Field Types to this Extended version of OptionTree. I've already added 5 new field types which will surely prove useful to the developers. I'm inspired by Redux and wish to replicate the same control set in my version of OptionTree. OptionTree already pretty close, my additional control types has made it more feature-rich than its earlier versions.

**More Customization Settings for Fields**

Current field types are good, but I'm willing to add more (optional) settings parameters to the fields. For example, the ON/OFF field of original OptionTree Framework is good as toggle switch, but you need to write a function over specific filters merely to change the text "on" and "off" which is shown on the toggle. I've added a new field type, bootstrap_toggle, which provides settings parameters in the Options array itself to set the captions for toggle and many more other design parameters, like color, width etc. I'm willing to add more settings to the fields, which will offer more flexibility to the Developers to write better Option Pages for their themes, plugins.

**Control Validation**

This is another feature inspired by Redux. OptionTree already supports "conditional display" of fields, but lacks in providing some basic validation rules for the fields. For example, a textbox added for Email Address should validate the entry for Email before the settings are saved. OptionTree (Extended) will offer these validation rules and settings for the developers to write fool-proof option pages.

**Support and Regular Updates**

Yes, I understand this is my part-time project. But I'm already 100% committed to this project. I don't want to make any upsell version out of it (like Redux). Once this Extended version reaches a level, the max what you will see here is a humble request for Donations, that's it. I'm committed to myself to keep this OptionTree (Extended) version as much regularly updated as possible.

**Suggestions and Comments are Welcome!**

Are you already OptionTree user? Your thoughts and suggestions are important to me. Please feel free to let me know where you want to see this Extended version excel on the basis of your experience with OptionTree (original) version.