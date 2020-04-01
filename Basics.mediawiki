# Property Binding

## Interpolation
- Are embedding expressions into marked up text.
- The text between the braces is the name of a component property
- The name will be replaced with the string value of the corresponding component property

HTML

`<h1>{{ title }}</h1>

<img src="{{itemImageUrl}}">`

TS

`export class PropertyBindingComponent {

  title: string = "Angular Basics";

  itemImageUrl: string = "./app/logo.png";
 ...
}`

