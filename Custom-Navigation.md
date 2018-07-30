Using with NavigationHeader
NavComponent = NavigationHeaderBackButton, NavigationHeaderTitle

```
NavComponent(props) => {
const state = props.navigationState;
const childState = state.children[state.index];
}
```
- State
```
children:(2) [{…}, {…}]
from:null
icon:ƒ TabIcon(props)
iconType:{name: "home", iconFunction: ƒ, iconStyle: {…}}
index:1
key:"0_main"
leftButtonIconStyle:{}
leftButtonTextStyle:{}
name:"main"
navBar:ƒ DrawerNavBar(props)
navigationBarStyle:{}
onPress:ƒ onPress()
parent:"tabbar"
parentIndex:0
pressOpacity:1
rightButtonIconStyle:{}
rightButtonTextStyle:{}
sceneKey:"main"
tabTitle:"Main"
type:"REACT_NATIVE_ROUTER_FLUX_JUMP"
```
- childState: 
```
backTitle:"Home"
clone:true
component:ƒ Connect(props, context)
from:null
index:0
key:"main_search_1_search"
leftButtonIconStyle:{}
leftButtonTextStyle:{}
name:"search"
navBar: CustomNavBar(props)
navigationBarStyle:{}
onRight:ƒ onRight(props)
parent:"main"
rightButtonIconStyle:{}
rightButtonTextStyle:{}
rightTitle:""
sceneKey:"search"
...custom prop set in the scene/Actions data object...
title:"..."
type:"REACT_NATIVE_ROUTER_FLUX_REFRESH"
```