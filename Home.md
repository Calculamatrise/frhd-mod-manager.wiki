### About
Free Rider Mod Manager is a powerful Chrome Web Store extension that allows you to easily integrate personalized scripts into Free Rider HD.

### Installation
[Add to Chrome](https://chromewebstore.google.com/detail/free-rider-mod-manager/ibipiaipelijncmejpfindopakhdhaco)

### Example script
Input display:
```js
ModManager.addEventListener(ThirdPartyScriptManager.Events.Draw, draw);

function draw({ detail: ctx }) {
    // Your code here...
}
```