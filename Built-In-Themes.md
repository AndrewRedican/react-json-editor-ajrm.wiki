## About Colors

+ The component's color palette can be specified using two properties: [**theme**](https://github.com/AndrewRedican/react-json-editor-ajrm#component-properties) and [**colors**](https://github.com/AndrewRedican/react-json-editor-ajrm#component-properties). 
+ The **theme** property is used to select a specific built-in theme by providing the corresponding name to it.
+ The **colors** property gives you the abbility to specify each of the colors in the color pallete. In other words, you can control the colors used for each type of token (ie. string, number, etc..) and background. Any colors assigned using the `colors` property have precedence over the built-in theme colors, thus theme colors are overrided.
+ All colors must be hexvalues. You may find some useful links [below]().
+ If no theme property is provided, the default colors used for this component correspond to `dark_vscode_tribute`.

### dark_vscode_tribute

| Type | Color |
| :--- |:-----:|
| default            | ![#D4D4D4](https://i.imgur.com/t5bxZpE.png) |
| background         | ![#1E1E1E](https://i.imgur.com/I7Jvh7n.png) |
| background_warning | ![#1E1E1E](https://i.imgur.com/I7Jvh7n.png) |
| string             | ![#CE8453](https://i.imgur.com/nMCTbe6.png) |
| number             | ![#B5CE9F](https://i.imgur.com/iN4BTvd.png) |
| colon              | ![#49B8F7](https://i.imgur.com/dihxGUV.png) |
| keys               | ![#9CDCFE](https://i.imgur.com/LVytkBn.png) |
| keys_whiteSpace    | ![#AF74A5](https://i.imgur.com/XtjnHih.png) |
| primitive          | ![#6392C6](https://i.imgur.com/OReddtN.png) |


### light_mitsuketa_tribute

| Type | Color |
| :--- |:-----:|
| default            | ![]() |
| background         | ![]() |
| background_warning | ![]() |
| string             | ![]() |
| number             | ![]() |
| colon              | ![]() |
| keys               | ![]() |
| keys_whiteSpace    | ![]() |
| primitive          | ![]() |

```
    default            : '#D4D4D4',
    background         : '#E3E9EA1A',
    background_warning : '#F443361A',
    string             : '#FA7921',
    number             : '#70CE35',
    colon              : '#49B8F7',
    keys               : '#59A5D8',
    keys_whiteSpace    : '#835FB6',
    primitive          : '#386FA4'
```
